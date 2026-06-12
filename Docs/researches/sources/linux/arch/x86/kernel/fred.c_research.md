# Research: sources/linux/arch/x86/kernel/fred.c

## Purpose
Initializes Flexible Return and Event Delivery (FRED) state on x86 CPUs. The file programs the architectural MSRs for event entry, stack-level selection, and per-level RSP values, then disables legacy syscall assumptions that are incompatible with FRED mode.

## Important APIs/Data Structures
- Per-CPU `fred_rsp0` caches the level-0 kernel stack pointer that must be written back into `MSR_IA32_FRED_RSP0` after hotplug.
- `cpu_init_fred_exceptions()` enables CR4.FRED, seeds the main FRED configuration MSR, and invalidates the IDT once the CPU should stop using legacy gates.
- `cpu_init_fred_rsps()` programs the exception stack-level map and the RSP1-RSP3 values used for DB, NMI, MC, and DF handling.
- Macros `FRED_STKLVL()` and the `FRED_*_STACK_LEVEL` constants encode the per-vector stack policy.

## Control Flow
The exception init path first forces `SS` to `__KERNEL_DS` so early kernel events do not save an unusable null selector into FRED frames. It then writes the configuration, clears the stack-level MSR, reloads cached RSP0, zeros the higher stack pointers, enables CR4.FRED, invalidates the IDT, and clears 32-bit fast-syscall CPU capabilities so `int $0x80` remains the 32-bit syscall path. Later, after CPU entry areas and IST equivalents exist, `cpu_init_fred_rsps()` maps specific exception vectors to higher FRED stack levels and points those levels at the per-CPU IST top addresses.

## Dependencies
Depends on descriptor helpers, FRED-specific MSR and bit definitions, per-CPU IST address helpers, and trap vector constants. It also assumes the surrounding CPU-entry code provides `asm_fred_entrypoint_user` and that entry areas are set up before stack pointers are programmed.

## Integration Points
This file is part of CPU bring-up and hotplug reinitialization. It bridges the generic x86 IRQ/exception initialization code with the newer FRED entry mechanism by ensuring that once FRED is enabled the IDT is treated as dead state.

## Risks
Enabling FRED too early or with stale stack pointers would strand the CPU without a valid exception-delivery path. The logic also deliberately tears down legacy IDT usage, so mixed FRED/non-FRED assumptions elsewhere in entry code become fatal rather than benign.

## Test/Build Signals
Build signals are successful compilation under `CONFIG_X86_FRED` with the expected entry symbols present. Runtime signals are indirect: CPUs survive hotplug, exceptions land on the expected FRED stacks, and no post-enable IDT use is observed.
