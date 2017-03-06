export SCRIPTPATH="${HOME}/tools/HabitatForMeteor/habitat/scripts";
export TARGET_SRVR="hab4metsrv";
export SETUP_USER="you";
export METEOR_SETTINGS_FILE="${HOME}/.ssh/hab_vault/settings.json";
export SOURCE_SECRETS_FILE="${HOME}/.ssh/hab_vault/secrets.sh";
export VIRTUAL_HOST_DOMAIN_NAME="moon.planet.sun";
export SOURCE_CERTS_DIR="/home/you/.ssh/hab_vault";
export YOUR_ORG="yourse1f-yourorg";
export YOUR_PKG="mmks";

Long dirty rerun on server :
============================
${SCRIPTPATH}/PushInstallerScriptsToTarget.sh ${TARGET_SRVR} ${SETUP_USER} ${METEOR_SETTINGS_FILE} ${SOURCE_SECRETS_FILE}

${SCRIPTPATH}/PushSiteCertificateToTarget.sh ${TARGET_SRVR} ${SOURCE_SECRETS_FILE} ${SOURCE_CERTS_DIR} ${VIRTUAL_HOST_DOMAIN_NAME};

ssh hab@hab4metsrv ". ~/.bash_login && ~/HabitatPkgInstallerScripts/HabitatPackageRunner.sh ${VIRTUAL_HOST_DOMAIN_NAME} ${YOUR_ORG} ${YOUR_PKG} ${semver} ${timestamp}";

