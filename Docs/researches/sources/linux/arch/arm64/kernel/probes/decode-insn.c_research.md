# Research: sources/linux/arch/arm64/kernel/probes/decode-insn.c

## Purpose
- Classifies AArch64 instructions for probing and decides whether they can run out-of-line, must be simulated, or must be rejected.
- Adds extra kprobe-only screening for exclusive access sequences that cannot be safely instrumented.

## Important APIs/Data Structures
- `enum probe_insn` from `decode-insn.h`: `INSN_REJECTED`, `INSN_GOOD_NO_SLOT`, `INSN_GOOD`.
- `arm_probe_decode_insn()`: generic decoder used by both kprobes and uprobes.
- `arm_kprobe_decode_insn()`: kprobe-specific wrapper that also checks atomic exclusive sequences.
- `struct arch_probe_insn` handler callback field populated with functions from `simulate-insn.c`.

## Control Flow
- `aarch64_insn_is_steppable()` filters out branches, exceptions, unsafe system instructions, literal loads, exclusives, and MOPS for out-of-line execution.
- `arm_probe_decode_insn()` fast-paths NOP simulation, returns direct single-step for safe instructions, otherwise assigns a simulation handler for a small whitelist of branch and PC-relative forms.
- `arm_kprobe_decode_insn()` adds literal-load simulation cases and then limits probing if a backward scan indicates the address is inside an exclusive load/store region.

## Dependencies
- Heavily depends on `asm/insn.h` classifier helpers and kprobes interfaces.
- Uses `kallsyms_lookup_size_offset()` and section knowledge to bound the atomic-region scan.

## Integration Points
- Called from `kprobes.c` during probe preparation and from `uprobes.c` during user instruction analysis.
- Dispatches directly to simulation entry points declared in `simulate-insn.h`.

## Risks
- Instruction classification drift versus architectural semantics can cause wrong-slot execution, incorrect simulation, or unsafe probing.
- The atomic scan is heuristic and symbol-bounded; unusual code layout could evade the intended exclusion.

## Test/Build Signals
- Probe acceptance or rejection is visible at registration time.
- Shared use by both kprobes and uprobes makes runtime coverage broader, but there is no dedicated in-file self-test.

