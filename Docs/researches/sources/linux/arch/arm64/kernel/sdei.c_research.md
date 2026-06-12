# Research: sources/linux/arch/arm64/kernel/sdei.c

## Purpose
- Provides arm64 architectural support for Software Delegated Exception Interface (SDEI) events, including private stacks, optional shadow call stacks, and event return routing.
- Adapts event handling to arm64 exception-level and unmapped-kernel configurations.

## Important APIs/Data Structures
- Per-CPU stack pointers: `sdei_stack_normal_ptr`, `sdei_stack_critical_ptr`.
- Per-CPU SCS pointers under `CONFIG_SHADOW_CALL_STACK`.
- `sdei_arch_get_entry_point()`: allocates required per-CPU resources and returns the assembly entry address used by firmware.
- `do_sdei_event()`: reconstructs interrupted register state, runs the generic SDEI handler, and chooses the return target.

## Control Flow
- Entry-point setup rejects unsupported nVHE configurations, allocates normal/critical stacks, optionally allocates matching SCS stacks, records whether firmware exit should use HVC or SMC, and returns either a trampoline alias or direct handler address.
- `do_sdei_event()` fetches clobbered argument registers from firmware context, invokes `sdei_event_handler()`, warns if the handler took a synchronous exception, and then decides whether to return to the interrupted context or to an IRQ-like vector path based on mode and interrupt masking.

## Dependencies
- Depends on SDEI generic code, SMCCC conduit selection, vmapped stack allocation, shadow call stack allocation, vbar/trampoline symbols, and exception/sysreg helpers.

## Integration Points
- Called when the SDEI driver probes/initializes and later on every firmware-delivered SDEI event.
- Interacts with arm64 vector mapping, KPTI trampolines, and generic event-dispatch code.

## Risks
- Resource allocation is per-CPU and split across normal/critical contexts; leaks or partial failures require careful cleanup.
- Returning to the wrong vector path after an event would corrupt control flow across EL0/EL1 boundaries.
- The warning about synchronous exceptions inside handlers highlights a deadlock/hyp-panic risk.

## Test/Build Signals
- Build behavior changes with `CONFIG_SHADOW_CALL_STACK` and `CONFIG_UNMAP_KERNEL_AT_EL0`.
- Runtime logs report unsupported boot modes, and successful event delivery depends on correct stack/SCS allocation.

