# Research: sources/linux/drivers/scsi/qla4xxx/ql4_dbg.h

## Purpose
This header defines compile-time debug-level macros for qla4xxx. It controls which debug statement blocks are compiled and, for some levels, whether they execute based on `ql4xextended_error_logging`.

## Important APIs/data structures
Macros include `DEBUG`, `DEBUG2`, `DEBUG2_3`, `DEBUG3`, `DEBUG4`, `DEBUG5`, `DEBUG7`, and `DEBUG9`. `QL_DEBUG_LEVEL_2` is always defined in this file, enabling error-level debug plumbing while higher levels are opt-in through commented defines.

## Control flow
The macros wrap caller-provided statements in `do { ... } while (0)` or compile them to empty blocks. `DEBUG2` and `DEBUG3` additionally check the runtime `ql4xextended_error_logging` value when their compile-time levels are enabled. `DEBUG2_3` executes unconditionally when level 2 is enabled.

## Dependencies
The header assumes `ql4xextended_error_logging` is declared elsewhere when `DEBUG2` or `DEBUG3` uses it. It also relies on callers passing syntactically complete statement blocks suitable for macro expansion.

## Integration points
Included by `ql4_def.h` and implementation files, these macros wrap register dumps, mailbox traces, reset-template logs, BSG diagnostics, and firmware recovery messages. They shape qla4xxx log verbosity without changing call sites.

## Risks
Because disabled debug arguments are not evaluated, side effects must never be placed only inside debug macro arguments unless they are purely diagnostic. `DEBUG2_3` becomes unconditional with level 2 enabled, so it can produce output even when extended logging is not set to 2 or 3. Compile-time toggles can hide format-string or type issues in disabled blocks.

## Test/build signals
Build signals include clean compilation with default settings and with individual `QL_DEBUG_LEVEL_*` options enabled. Runtime signals include expected verbosity changes when `ql4xextended_error_logging` is set and no functional dependency on code inside disabled debug macros.
