# Research: sources/linux/tools/perf/util/intel-pt-decoder/intel-pt-insn-decoder.h

## Purpose
This header declares the Intel PT instruction decoder abstraction used to classify x86 instructions while reconstructing trace control flow.

## Important APIs/Data Structures
`INTEL_PT_INSN_DESC_MAX` limits formatted instruction descriptions, and `INTEL_PT_INSN_BUF_SZ` stores up to 16 instruction bytes. `enum intel_pt_insn_op` classifies operations such as call, return, conditional jump, jump, loop, interrupt return, software interrupt, syscall/sysret, VM entry, and ERET variants. `enum intel_pt_insn_branch` classifies branch shape as none, indirect, conditional, or unconditional.

`struct intel_pt_insn` stores operation, branch type, emulated PTWRITE flag, instruction length, relative displacement, and raw bytes. Public functions decode instructions, name operations, format descriptions, and convert operation classes to perf IP branch flags.

## Control Flow
Callers pass bytes and execution mode to `intel_pt_get_insn()`. If decoding succeeds, they can use `intel_pt_insn_type()` to synthesize branch flags or `intel_pt_insn_desc()` for logging/debug output.

## Dependencies
The header depends only on standard size and integer types. The implementation depends on the x86 instruction decoder and perf sample flag definitions.

## Integration Points
Intel BTS and Intel PT decoders use this abstraction to decide whether a source IP is a call, return, syscall, interrupt, VM entry, or other branch-like instruction. Logging uses the description helpers.

## Risks
The abstraction is x86-oriented despite being in a generic decoder directory. New instruction classes must be reflected in operation names, description formatting, branch flag mapping, and users that interpret `emulated_ptwrite`.

## Test/Build Signals
Tests should feed representative x86 and x86-64 instruction bytes for calls, returns, jumps, loops, interrupts, syscalls, sysrets, VM entry, ERET variants, and invalid/truncated instructions. Build checks should ensure the 16-byte buffer remains compatible with x86 maximum instruction size constants.
