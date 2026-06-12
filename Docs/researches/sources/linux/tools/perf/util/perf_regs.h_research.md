# Research: sources/linux/tools/perf/util/perf_regs.h

## Purpose
`perf_regs.h` declares perf's cross-architecture register API and the backend hooks that architecture-specific util files must implement.

## Important APIs/Data Structures
- `SDT_ARG_VALID` and `SDT_ARG_SKIP` define SDT operand parser outcomes.
- Public helpers include `perf_sdt_arg_parse_op()`, register mask/name/value helpers, and IP/SP lookup helpers.
- Backend declarations follow the `__perf_reg_*_<arch>()` and `__perf_sdt_arg_parse_op_<arch>()` naming scheme.
- `DWARF_MINIMAL_REGS()` builds a minimal register mask containing only IP and SP.

## Control Flow
Callers include this header and invoke the public helpers without knowing the current architecture. The C implementation dispatches to the backend declarations in this header. `DWARF_MINIMAL_REGS()` is an inline helper that calls the public IP/SP queries and combines their bit positions.

## Dependencies
- Linux integer types and compiler annotations.
- Forward declaration of `struct regs_dump`, with the concrete type supplied by sample handling code.
- Architecture backend object files must provide the declared symbols at link time.

## Integration Points
- Shared by perf sample formatting, probe handling, SDT conversion, and architecture-specific register files.
- Gives DWARF-related paths a compact way to request enough registers for stack and instruction context.

## Risks
- The inline minimal mask shifts by returned register IDs; unknown architectures returning zero can produce a misleading mask rather than a hard failure.
- Header/backend drift causes link failures or incorrect dispatch.
- Adding a new architecture requires coordinated declarations, implementation, and switch logic in `perf_regs.c`.

## Test/Build Signals
- Link-time coverage verifies that all enabled architecture backend symbols exist.
- Runtime coverage should validate `DWARF_MINIMAL_REGS()` and register names on every supported architecture.
- SDT probe tests exercise the operand parser declarations for x86, PowerPC, s390, and AArch64.
