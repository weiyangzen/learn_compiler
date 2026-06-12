# Research: sources/linux/arch/sparc/kernel/hvcalls.S

## Purpose
Implements SPARC64 sun4v hypervisor call wrappers in assembly. Each wrapper marshals arguments into the expected trap registers, executes the fast/core hypervisor trap, and normalizes return values for C callers.

## Important APIs/Data Structures
- Exports wrappers such as `sun4v_devino_to_sysino`, `sun4v_intr_{get,set}{enabled,state,target}`, `sun4v_cpu_*`, `sun4v_mmu_*`, `sun4v_{get,set}_version`, `sun4v_tod_{get,set}`, and console helpers.
- Uses trap opcodes/constants like `HV_FAST_TRAP`, `HV_CORE_TRAP`, and the specific `HV_FAST_*`/`HV_CORE_*` function ids.

## Control Flow
- Most entries simply load `%o5` with the function number, execute `ta`, and return.
- Some wrappers post-process outputs, for example copying secondary return registers to caller-provided pointers or converting `sun4v_cpu_state()` errors into negative values.
- Time/version helpers store returned values through pointers before returning status.

## Dependencies
- Depends on the sun4v hypervisor ABI defined in `<asm/hypervisor.h>`.
- Consumers include IRQ setup, boot trampolines, HV API negotiation, timekeeping, and console code.

## Integration Points
- Low-level ABI layer under virtually all sun4v-specific C code in this subset.
- Separates assembly trap mechanics from the rest of the platform logic.

## Risks
- Wrapper correctness is entirely ABI-sensitive: wrong register placement or return handling breaks every caller above it.
- Some helpers encode policy, such as the signed return transformation in `sun4v_cpu_state()`.

## Test/Build Signals
- Build signal is successful assembly/export of the wrappers.
- Runtime validation comes from higher-level sun4v subsystems functioning: IRQ targeting, CPU bring-up, MMU mapping, version negotiation, and TOD/console calls.
