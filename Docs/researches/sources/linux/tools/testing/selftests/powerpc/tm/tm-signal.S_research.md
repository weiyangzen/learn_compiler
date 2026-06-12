# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-signal.S

## Purpose
Assembly loader that seeds nonvolatile GPR, FPR, VMX, and VSX state before signaling in transactional contexts. This file has 110 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `tm_signal_self_context_load`.

## Control Flow
Assembly entry points are reached from C harnesses or process startup. The code uses PowerPC instructions directly, branches through labeled blocks, and returns or exits through the ABI expected by the caller.

## Dependencies
Explicit includes/imports: `basic_asm.h`, `gpr_asm.h`, `fpu_asm.h`, `vmx_asm.h`, `vsx_asm.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior; signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations; assembly depends on exact PowerPC instruction encoding, register conventions, and build flags.

## Test/Build Signals
Assembler and linker success confirm symbol compatibility; runtime signal comes from the C harness or startup wrapper that calls these labels. Feature probes may skip on unsupported hardware or kernel configuration. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.
