## Various methods of getting URL of a workflow

### Galaxy workflows
For example if we want to get the workflow of [Virtual screening of the SARS-CoV-2 main protease](https://usegalaxy.eu/u/timdudgeon/w/xchem-combined)

<details>
<summary>Workflow URL from training/tutorial website</summary>

* To get the above workflow which is listed in [COVID-19 analysis cheminformatics](https://covid19.galaxyproject.org/cheminformatics/) as training
* Right click on the workflow link and copy the URL as shown in the image
[[images/galaxy-workflow-url_training.png]]

</details>

<details>
<summary>Workflow URL from usegalaxy.* workflows</summary>

The same workflow can also be obtained with following methods:
* Getting the URL from the browser address bar while working with workflows in Galaxy. This will also give the same URL as obtained from training/tutorial website.
[[images/galaxy-workflow-url_browser.png]]

* Getting the URL of workflow .ga file which has the workflow id in resepct to corresponding usegalaxy.\*. Which is located on the right side in the specific workflow window of usegalaxy.\*
[[images/galaxy-workflow-url_ga_file.png]]

After copying we get URL such as: [https://usegalaxy.eu/workflow/export_to_file?id=d215fbfaf38f2ff0](https://usegalaxy.eu/workflow/export_to_file?id=d215fbfaf38f2ff0). Which upon clicking allows us to download the galaxy workflow file (.ga format). 
</details>

### MyExperiment Workflows

<details>
<summary>Workflow URL from myexperiment.org workflows</summary>
Getting the URL of a workflow in myexpeworkflow from workflows which are set to download for anyone in share.

* Switch to <strong>My Workflows</strong> in myexperiments.org
[[images/myexperiments-myworkflows.png]]

* Copy URL from download button with right click
[[images/myexperiments-copy-workflowurl.png]]
</details>


## Uploadinging into workflowhub
<details>
<summary>Select create workflow</summary>

[[images/create-workflow.PNG]]
</details>

<details>
<summary>Pasting the URL into workflowhub</summary>

* Choose suitable options among 
  * Register an existing Workflow RO Crate 
  [[images/register_existing_workflow_remote.png]]
  * Register just a workflow
* Choose Remote URL 
* Paste the URL and click on Test
* Select the Workflow type if it is automatically not detected
* In this instance specify the workflow type as "Galaxy"
* If you have URL with workflow ID as shown above then it would be as follows
[[images/galaxy-workflow-url_ga_file-remote.png]]
* You can also choose if you want to upload a copy of workflow file
* Click on Register to register the workflow
* In the next screen fill out project related form to complete the registration of workflow
* In the end click on Upload and Save

</details>

