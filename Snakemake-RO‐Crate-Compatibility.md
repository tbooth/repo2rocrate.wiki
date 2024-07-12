> [!IMPORTANT]
> This page is serving as a temporary parking space for info I'm collecting.
> If it ever proves more generally useful it should find a more permanent home.

# RO-Crate in very brief

[RO-Crate](https://www.researchobject.org/ro-crate/specification/1.1/structure.html) is a standard for packaging
research data with metadata (in a JSON-LD format).

[Workflow RO-Crate](https://about.workflowhub.eu/Workflow-RO-Crate/) is a profile (specialization) of RO-Crate that is for sharing executable workflows. Specifically, it's the way WorkflowHub.eu [imports](https://about.workflowhub.eu/developer/ro-crate-api/) and exports workflows.

[Testing RO-Crate](https://crs4.github.io/life_monitor/workflow_testing_ro_crate) is a specialization of *Workflow RO-Crate* that adds information on CI testing of workflows.
[repo2rocrate](https://github.com/crs4/repo2rocrate) helps users to make a Testing RO-Crate starting with a GIT repo. Since a *Testing RO-Crate* is also a *Workflow RO-Crate* then any complete *Testing* crate should be importable into WorkflowHub.
(TODO - upload a sample testing RO-Crate to [dev.workflowhub.eu](dev.workflowhub.eu) to check if WorkflowHub does anything with the test info, or just stores it)

[Provenance Run Crate](https://www.researchobject.org/workflow-run-crate/profiles/provenance_run_crate/) is an extension of [Workflow Run Crate](https://www.researchobject.org/workflow-run-crate/profiles/0.5/workflow_run_crate/) which is in turn an extension of *Workflow RO-Crate*. Here we are capturing both the workflow (as would be shared in WorkflowHub) and the details of running the workflow (in Snakemake terms, the DAG) which is execution dependent.
[ro-crate_snakemake_tooling](https://github.com/UoMResearchIT/ro-crate_snakemake_tooling/blob/main/Report_to_ROcrate.md) is a repo containing initial efforts to auto-extract the provenance information from a Snakemake workflow in a way that satisfies the *Provenance Run Crate* requirements.

# repo2crate

This is not Snakemake specific and does not involve any Snakemake code. There is [some internal code](https://github.com/crs4/repo2rocrate/blob/main/repo2rocrate/snakemake.py) logic for parsing the Snakefile directly to obtain the language version, as well as inspecting the layout of files according to [the best practises](
https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html#uploading-workflows-to-workflowhub).

Devs are: @simleo

# Report to RO-crate

Initially started as an attempt in the iBOL Europe Hackathon to scrape the [report.html](https://snakemake.readthedocs.io/en/stable/snakefiles/reporting.html) from a Snakemake run for provenance info, specifically where
the tools for a job are defined in a per-rule Conda env.yaml file.

The initial approach of parsing the report.html could definitely be improved by using a Snakemake reporter plugin, and initial work in this direction has been committed to the repository. However, this will not address the fundamental issues noted by @tbrown91. That is, Snakemake makes only implicit connections between the jobs it runs and the tools it uses, so a bunch of assumptions need to be made. Perhaps mandating the use of (tool wrappers)[https://snakemake-wrappers.readthedocs.io/en/stable/] would be more effective? But it would also be much more restricting on workflow authors.

Capturing full provenance is not necessary for WorkflowHub compatibility (WorkflowHub deals in workflow re-use, not recording the details of a specific workflow run) but there is going to be some overlap.

Devs are: @douglowe, @tbrown91, @fbartusch

# Other efforts

In personal correspondence, Johannes mentioned that Maciek Bak might be working on something with creating RO-Crate output from a reporter plugin. I have no further info on this just now.

Devs are: @AngryMaciek, @johanneskoester

