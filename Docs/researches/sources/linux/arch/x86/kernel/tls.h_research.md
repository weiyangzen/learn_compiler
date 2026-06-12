# Research: sources/linux/arch/x86/kernel/tls.h

## Purpose
Declares the internal regset callback entry points for the x86 TLS implementation so other kernel code can reference them without depending on `tls.c` internals.

## Important APIs and Data Structures
- `regset_tls_active`
- `regset_tls_get`
- `regset_tls_set`
- Includes `linux/regset.h` for the callback function types.

## Control Flow
There is no executable control flow in this header. Its role is to provide typed declarations that allow the TLS regset handlers implemented in `tls.c` to be plugged into regset tables elsewhere in the architecture or ptrace code.

## Dependencies
Depends only on the regset type definitions from `<linux/regset.h>`.

## Integration Points
Acts as the narrow interface between TLS descriptor management and regset/ptrace integration code. It keeps the symbol contract explicit without exposing the rest of `tls.c`.

## Risks
Low direct runtime risk because it is declarative, but mismatched signatures here would break build-time type checking or cause incorrect regset hookups.

## Test/Build Signals
Primary signal is successful compilation and linkage of the TLS regset plumbing. Functional runtime coverage comes indirectly from ptrace/regset operations that invoke the callbacks from `tls.c`.
