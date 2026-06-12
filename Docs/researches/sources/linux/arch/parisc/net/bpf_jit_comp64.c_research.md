# Research: sources/linux/arch/parisc/net/bpf_jit_comp64.c

## Purpose
This file is the 64-bit PA-RISC eBPF JIT backend. It emits HPPA64 code for BPF instructions, using native 64-bit registers instead of the split high/low model needed on 32-bit systems.

## Important APIs / Data Structures
The central mapping is `regmap[]`, which assigns each BPF register to a single HPPA register. Important emitters include `emit_imm32()`, `emit_imm()`, `emit_jump()`, `emit_branch()`, and bitfield helpers such as `emit_hppa64_depd()`, `emit_hppa64_extrd()`, and `emit_hppa64_shrd()`. `__build_epilogue()` restores saved state and converts the BPF return value back into the ABI return register with explicit 32-bit sign extension.

## Control Flow
The backend emits native-register operations whenever possible. Immediate loads first build the lower 32 bits and only synthesize upper bits if needed. Branch emission chooses a short relative form when the offset fits; otherwise it falls back to loading an absolute target into a register and branching indirectly. Exit handling mirrors the 32-bit backend but uses 64-bit frame and restore instructions.

## Dependencies
It depends on `linux/bitfield.h`, `linux/bpf.h`, `linux/filter.h`, `linux/libgcc.h`, and the shared HPPA JIT header. Generic JIT core functions supply iteration, binary allocation, and entrypoints into this backend.

## Integration Points
`bpf_jit_core.c` uses this file on 64-bit PA-RISC configurations. The file also integrates with common BPF helper-call expectations, tail-call counter handling, and the generic executable-image locking and icache flush pipeline.

## Risks
Long-branch handling assumes executable code remains below 4 GB, which is explicitly checked and warned about. There is also an in-file TODO about `bpf_jit_needs_zext()` and an unexplained extra `nop` in the epilogue, both signs that control-flow and ABI corner cases are delicate.

## Test / Build Signals
Successful kernel builds on `CONFIG_64BIT` PA-RISC with eBPF JIT enabled are the primary build signal. Runtime confidence comes from correct execution of 64-bit arithmetic, branches that exceed short-range encodings, helper calls, and tail calls.
