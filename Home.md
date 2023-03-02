Welcome to the automated-smart-management wiki!

[Automated Smart Management Workshop: CentOS/RHEL migration and upgrade](https://aap2.demoredhat.com/exercises/ansible_smart_mgmt/3-convert2rhel/)


EXTRA CREDIT - Infrastructure-as-Code “Choose Your Own Adventure”

Fork Automated Smart Management repo to individual GitHub account Before we begin, you’ll need to fork the Automated Smart Management repo into your personal GitHub account. If you do not have an individual GitHub account, you will need to create one to proceed. Utilization of a source code management (SCM) system is central to the “infrastructure as code” concepts put forth in this lab exercise, and in this case, GitHub is our SCM.
Once logged into GitHub navigate to the Red Hat Partner Tech repo for Automated Smart Management repo. Next, on the Automated Smart Management repo page, in the top, upper right of the page, click “Fork”. This will create a “forked” Automated Smart Management repo in your personal GitHub account.

Switch the “Automated Management” project in AAP to utilize your newly cloned repo. The following files are some good places to start looking to see where you can adjust the Extra Vars instance tags to select/filter what particular instances that a job template/playbook gets run against:

group_vars/control/inventories.yml

group_vars/control/job_templates.yml

Once the updates are made, commit and push these changes to the cloned repo, followed by running the “SETUP / Controller” job template, which will propogate the changes to AAP itself. …