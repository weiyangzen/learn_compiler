# Research: sources/linux/arch/arm64/kernel/armv8_deprecated.c

## Purpose
- Implements software emulation and optional hardware enablement control for deprecated or obsolete AArch32 instructions on ARM64 systems.

## Important APIs/data structures
- `struct insn_emulation` describes one emulated instruction family with name, status, emulation callback, optional hardware mode callback, and sysctl metadata.
- Instruction-family handlers cover SWP or SWPB emulation, CP15 barrier emulation, and SETEND emulation when the relevant configs are enabled.
- `try_emulate_armv8_deprecated()` is the main dispatcher invoked from trap handling, and `armv8_deprecated_init()` registers sysctls plus CPU hotplug hooks.

## Control flow
- On an undefined-instruction trap, the dispatcher iterates enabled emulations and lets the first matching handler decode and emulate the instruction.
- SWP emulation validates condition codes, checks user accessibility, loops a bounded LL or SC exchange sequence, reports perf and trace events, warns ratelimited, and advances the faulting PC.
- CP15 barrier and SETEND handlers decode specific encodings, emulate semantics in software or by toggling PSTATE endianness, emit trace or warning signals, and skip the original instruction.
- Initialization chooses default modes by status, optionally disables unavailable emulations based on CPU capabilities, registers `abi/...` sysctls, and applies requested hardware mode on all CPUs.

## Dependencies
- Depends on trap handling, AArch32 instruction decode helpers, sysreg access, user access primitives, perf software events, sysctl registration, on_each_cpu, and CPU hotplug state management.

## Integration points
- Hooks into undefined-instruction handling for compat tasks and exposes policy control through sysctl so administrators can prefer software emulation, hardware support, or complete undef.

## Risks
- These handlers are entered from fault context and manipulate user registers directly, so decode mistakes can corrupt compat task state.
- The SWP path mixes user access enablement, LL or SC retry, signal-pending checks, and emulation warnings, making it one of the more delicate compat fallback paths.
- Mode changes race with incoming traps, which is why the dispatcher deliberately emulates even during some transitions to avoid spurious UNDEF behavior.

## Test/build signals
- Build and runtime behavior depend on `CONFIG_SWP_EMULATION`, `CONFIG_CP15_BARRIER_EMULATION`, and `CONFIG_SETEND_EMULATION`.
- Sysctls under `abi/` and ratelimited kernel warnings are the clearest runtime signals.
