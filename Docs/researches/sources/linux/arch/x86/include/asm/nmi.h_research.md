# Research: sources/linux/arch/x86/include/asm/nmi.h

## Purpose
Defines the x86 NMI handler registration interface, NMI type classification, panic policy knobs, and a small amount of PMU/NMI resource reservation state.

## Important APIs/Data Structures
- `reserve_perfctr_nmi()`, `release_perfctr_nmi()`, `reserve_evntsel_nmi()`, and `release_evntsel_nmi()` expose PMU resource arbitration under local APIC builds.
- `unknown_nmi_panic`, `panic_on_unrecovered_nmi`, and `panic_on_io_nmi` are the policy knobs exported to the rest of the x86 NMI code.
- `enum { NMI_LOCAL, NMI_UNKNOWN, NMI_SERR, NMI_IO_CHECK, NMI_MAX }`, `nmi_handler_t`, and `struct nmiaction` define the handler registration vocabulary.
- `register_nmi_handler()`, `unregister_nmi_handler()`, `set_emergency_nmi_handler()`, `stop_nmi()`, `restart_nmi()`, and `local_touch_nmi()` are the primary control hooks.

## Control Flow
- Handler registration is list-based; `register_nmi_handler()` creates a static `nmiaction` and forwards it to `__register_nmi_handler()`.
- The `NMI_FLAG_FIRST` flag allows one handler to run before the rest of the chain for a given NMI type.
- The documentation explains that unknown NMIs may be reoffered to handlers registered for `NMI_UNKNOWN` when the source cannot be identified.

## Dependencies
- Depends on IRQ work, power management, IRQ definitions, and I/O helpers.
- PMU-specific reservation hooks are only present when `CONFIG_X86_LOCAL_APIC` is enabled.

## Integration Points
- Used by x86 trap/NMI dispatch, PMU code, and any subsystem that needs to claim or diagnose a particular class of NMI.
- The policy globals integrate with sysctl/boot-parameter style panic behavior.

## Risks
- NMI ordering and source attribution are delicate. Registering the wrong handler type or relying on unknown-NMI fallback too heavily can produce duplicate handling or panics.
- Because NMIs can interrupt almost anything, handlers must be extremely conservative about what they do even though the header itself cannot enforce that.

## Test/Build Signals
- The main build signal is `CONFIG_X86_LOCAL_APIC` for PMU-reservation hooks.
- Successful registration and dispatch of type-specific NMI handlers is the practical runtime validation.
