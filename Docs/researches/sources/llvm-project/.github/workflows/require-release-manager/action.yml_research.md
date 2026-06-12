# Research: sources/llvm-project/.github/workflows/require-release-manager/action.yml

## Purpose
Composite action that enforces release-manager authorization before privileged release operations.

## Important APIs/data structures
Inputs are GitHub App client ID and private key; steps create an app token and run a github-script permission check.

## Control flow
It mints a GitHub App token with needed permissions and checks the triggering actor against release-manager authorization rules.

## Dependencies
Depends on create-github-app-token, github-script, LLVM_TOKEN_GENERATOR secrets, and GitHub organization/team APIs.

## Integration points
Reused by release workflows before uploads or Doxygen publication.

## Risks
Authorization logic is embedded in JavaScript and tied to org/team state; secret misconfiguration blocks releases.

## Test/build signals
Passing permission check is the signal; failure stops dependent release jobs.
