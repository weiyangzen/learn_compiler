# Research: sources/linux/include/linux/static_key.h

## Purpose
This compatibility header includes `linux/jump_label.h`, which contains the static key and jump label APIs.

## Important APIs/Data Structures
No independent APIs or structures are defined here. Included APIs include `struct static_key`, typed static keys, and `static_branch_*()` helpers from `jump_label.h`.

## Control Flow
The header performs a single include. All static-key control flow, jump-label patching, and fallback behavior comes from `jump_label.h`.

## Dependencies
Its only direct dependency is `linux/jump_label.h`.

## Integration Points
It preserves include compatibility for users that refer to static keys through `static_key.h`.

## Risks
The wrapper can obscure the actual dependency on jump labels. Any behavioral analysis or bug fix must inspect `jump_label.h` and architecture jump-label support.

## Test/Build Signals
The signal is successful compilation of code including `linux/static_key.h` across jump-label enabled and fallback configurations.
