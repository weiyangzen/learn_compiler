# Research: sources/linux/drivers/scsi/bnx2fc/bnx2fc_debug.h

## Purpose
`bnx2fc_debug.h` defines the driver debug mask bits, lightweight macro logging for ELS/miscellaneous paths, and prototypes for formatted debug helpers implemented in `bnx2fc_debug.c`.

## Important APIs/Data Structures
Important definitions:

- Log masks: `LOG_IO`, `LOG_TGT`, `LOG_HBA`, `LOG_ELS`, `LOG_MISC`, and `LOG_ALL`.
- External control variable: `extern unsigned int bnx2fc_debug_level`.
- Macros: `BNX2FC_ELS_DBG(fmt, ...)` and `BNX2FC_MISC_DBG(fmt, ...)`, both guarded by `unlikely(bnx2fc_debug_level & mask)`.
- Prototypes with `__printf` checking: `BNX2FC_IO_DBG()`, `BNX2FC_TGT_DBG()`, and `BNX2FC_HBA_DBG()`.

## Control Flow
The macros inline a simple bit-test around `pr_info()`. The function prototypes direct callers to the `.c` implementations, where additional context checks select SCSI host logging or fallback logging.

## Dependencies
The header expects kernel logging, branch prediction, and `__printf` annotation support from headers included before or through `bnx2fc.h`. It references `struct bnx2fc_cmd`, `struct bnx2fc_rport`, and `struct fc_lport`, which are declared before inclusion at the end of `bnx2fc.h`.

## Integration Points
Included by `bnx2fc.h`, this file makes debug facilities available to every driver implementation object. The `bnx2fc_debug_level` module parameter is defined in `bnx2fc_fcoe.c`, and the function bodies are linked from `bnx2fc_debug.o`.

## Risks
The macros use raw `pr_info()` without object lifetime checks, so callers are responsible for passing safe format arguments. Excessive debug output can be noisy and expensive on fast paths. Format-string annotation reduces, but does not eliminate, risk from mismatched varargs.

## Test/Build Signals
Build signals include successful `__printf` checking and linking with `bnx2fc_debug.c`. Runtime signals are controlled debug output when the module parameter enables selected masks and no output when masks are clear.
