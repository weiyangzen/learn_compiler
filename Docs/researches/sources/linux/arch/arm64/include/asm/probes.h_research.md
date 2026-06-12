# Research: sources/linux/arch/arm64/include/asm/probes.h

## Purpose
This header defines the arm64 instruction-probe metadata used by kprobes and related breakpoint instrumentation code.

## Important APIs/data structures
The central API type is `probes_handler_t`, a callback taking an opcode, address, and `pt_regs`. `struct arch_probe_insn` stores a handler pointer. Under `CONFIG_KPROBES`, `kprobe_opcode_t` is defined as little-endian 32-bit instruction storage and `struct arch_specific_insn` adds the decoded probe info, the out-of-line execution (`xol_insn`) slot, and `xol_restore` address.

## Control flow
There is no runtime algorithm in the header; it describes the data contract that the arm64 kprobes implementation uses. The only conditional flow is compile-time inclusion of the extra `arch_specific_insn` metadata when kprobes support is enabled.

## Dependencies
It depends on `asm/insn.h` for instruction typing and on the general trap/register context through the callback signature.

## Integration points
The kprobes engine, instruction decoder, and out-of-line single-step machinery consume these types. The `pt_regs` parameter ties it back to the exception entry/ptrace definitions in `asm/ptrace.h`.

## Risks
The XOL restore address is critical for resuming execution after a probed instruction. Any mismatch between stored opcode type, endianness, or restore bookkeeping would break probe execution. Because the header is a data contract, bugs usually originate in consumers but manifest through these fields.

## Test/build signals
Build-time validation is mainly `CONFIG_KPROBES` coverage. Runtime validation comes from kprobe self-tests, breakpoint insertion/removal, and successful single-stepping of probed instructions on arm64.
