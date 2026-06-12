# Research: sources/linux/arch/mips/dec/ecc-berr.c

## Purpose
- Handles bus-error exceptions and interrupts on ECC-equipped DEC systems such as KN02, KN03, KN05, and DS5900-class machines.

## Important APIs and Data Structures
- Main handlers are `dec_ecc_be_handler()`, `dec_ecc_be_interrupt()`, and `dec_ecc_be_init()`.
- Internal state uses `kn0x_erraddr` and `kn0x_chksyn` pointers to machine-specific error and syndrome registers.
- `dec_ecc_be_backend()` decodes error origin, cycle type, ECC syndrome, and whether the fault is fixable, discardable, or fatal.

## Control Flow
- Initialization picks register bases for KN02 versus KN03/KN05 style systems and enables ECC detection/correction in control registers.
- On error, the backend reads error address and syndrome state, acknowledges non-ECC errors early, classifies the event, optionally rewrites memory for corrected single-bit ECC reads, and returns a `MIPS_BE_*` action.
- Interrupt context treats discardable errors as handled and otherwise escalates to a fatal die path with register prints.

## Dependencies
- Depends on machine-type and CPU-type detection, ECC register definitions, MIPS trap infrastructure, and interrupt-time register capture.

## Integration Points
- Installed by `dec/setup.c` as the machine bus-error exception handler and bus interrupt action for ECC-based systems.

## Risks
- The single-bit rewrite path deliberately touches the failing memory location; if address decoding is wrong this could corrupt unrelated state.
- Error reporting is rate-limited and partly heuristic, especially around syndrome classification and pipelined read address adjustment.

## Test/Build Signals
- Signals include successful ECC control-register initialization and sane behavior for corrected single-bit errors versus fatal multi-bit faults.
