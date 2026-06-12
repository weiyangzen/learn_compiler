# Research: sources/linux/drivers/char/hw_random/n2-asm.S

## Purpose
Provides SPARC assembly wrappers for Niagara2 RNG hypervisor fast traps. These stubs are the low-level ABI layer used by the higher-level `n2-rng` driver.

## Important APIs/data structures
- Entry points:
  - `sun4v_rng_get_diag_ctl`
  - `sun4v_rng_ctl_read_v1`
  - `sun4v_rng_ctl_read_v2`
  - `sun4v_rng_ctl_write_v1`
  - `sun4v_rng_ctl_write_v2`
  - `sun4v_rng_data_read_diag_v1`
  - `sun4v_rng_data_read_diag_v2`
  - `sun4v_rng_data_read`
- Hypervisor trap numbers from `<asm/hypervisor.h>`.
- Shared declarations from `"n2rng.h"`.

## Control flow
- Each wrapper loads the appropriate hypervisor fast-call opcode into `%o5`, executes `ta HV_FAST_TRAP`, and stores returned register values to caller-provided memory when needed.
- The v2 control-read path uses a full stack frame so it can return more values across `%o1-%o4`.
- Data-read wrappers return trap status in `%o0` and copy returned random/control data from output registers into memory.

## Dependencies
- SPARC64 ABI, hypervisor fast-trap interface, and the companion C driver/object list from `Makefile`.

## Integration points
- Built as part of `n2-rng.o` via `n2-rng-y := n2-drv.o n2-asm.o`.
- Serves only as a callable backend for the Niagara2 C driver; it exposes no direct Linux subsystem registration.

## Risks
- Pure ABI glue: any mismatch with hypervisor calling conventions or `n2rng.h` prototypes breaks the whole driver.
- Hard to test in isolation because correctness depends on real sun4v hypervisor behavior.

## Test/build signals
- Build signal: assembler/link integration into the `n2-rng` composite object.
- Runtime validation comes indirectly from successful Niagara2 RNG driver calls; this file has no standalone diagnostics.
