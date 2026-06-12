# Research: sources/linux/arch/arm/mach-rpc/fiq.S

## Purpose
Provides the default RiscPC FIQ handler used to disable the IOC FIQ source and return safely.

## Important APIs/Data Structures
- `rpc_default_fiq_start` is the handler entry.
- `rpc_default_fiq_end` marks its end for installation by the IRQ/FIQ setup code.
- Uses `IOC_BASE`-derived constants to write the IOC FIQ disable register.

## Control Flow
The handler reconstructs the IOC base address, stores to the FIQ disable register at offset `0x38`, and returns from exception with `subs pc, lr, #4`.

## Dependencies
Depends on Acorn hardware base-address definitions and ARM FIQ return semantics.

## Integration Points
Installed by `rpc_init_irq()` in `irq.c` as the baseline FIQ routine before device-specific users claim something more specialized.

## Risks
Very small but very privileged; wrong address math or return semantics would break all FIQ handling on the platform.

## Test/Build Signals
Indirectly validated by successful FIQ initialization and correct masking of unused FIQ sources.
