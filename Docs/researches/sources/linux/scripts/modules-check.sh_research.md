# Research: sources/linux/scripts/modules-check.sh

## Purpose
`modules-check.sh` detects module name collisions in a `modules.order` file.

## Important APIs/Data Structures
The script API is `modules-check.sh <modules.order>`. It strips directory names, sorts basenames, and finds duplicates with `uniq -d`.

## Control Flow
After argument validation, `check_same_name_modules()` identifies duplicate object basenames, prints all colliding `.ko` paths derived from matching `.o` entries, sets `exit_code=1`, and exits with that status.

## Dependencies
It depends on POSIX shell, `sed`, `sort`, and `uniq`.

## Integration Points
Kbuild can run it after constructing module order to prevent install-time or depmod conflicts.

## Risks
It only checks basename collisions, which is exactly the module filename collision surface but not broader alias or symbol conflicts.

## Test/Build Signals
No output and exit 0 means names are unique. Collisions emit `error: the following would cause module name conflict:` and exit nonzero.
