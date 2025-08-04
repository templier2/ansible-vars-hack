ansible-playbook -i inv/ working.yml

PLAY [Setup Nextcloud] *********************************************************

TASK [role1 : Print version variable] ******************************************
ok: [localhost] => {
    "msg": "Host localhost has version: 1.2.3"
}

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

ansible-playbook -i inv/ broken.yml

PLAY [Setup Nextcloud] *********************************************************

TASK [role1 : Print version variable] ******************************************
ok: [localhost] => {
    "msg": "Host localhost has version: figvam"
}

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
