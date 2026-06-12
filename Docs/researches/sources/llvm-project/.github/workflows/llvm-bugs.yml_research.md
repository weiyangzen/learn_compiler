# Research: sources/llvm-project/.github/workflows/llvm-bugs.yml

## Purpose
Sends notifications for new or updated LLVM bug issues.

## Important APIs/data structures
Single job uses `actions/github-script` with issue event data and environment values.

## Control flow
When the configured issue event fires, the script formats and sends a notification through GitHub scripting logic.

## Dependencies
Depends on GitHub issue events, github-script, and any secrets/env used by the notification script.

## Integration points
Connects GitHub issue activity to LLVM bug notification channels.

## Risks
Notification behavior is embedded in JavaScript; API or channel failures may not be visible to contributors.

## Test/build signals
Successful github-script execution and delivered notification are the signals.
