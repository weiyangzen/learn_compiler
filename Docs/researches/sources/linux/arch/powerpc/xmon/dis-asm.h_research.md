# Research: sources/linux/arch/powerpc/xmon/dis-asm.h

## Purpose
This header provides the xmon disassembly interface, declaring architecture-specific instruction printers when disassembly is enabled and lightweight hex fallbacks otherwise.

## Important APIs/data structures
- Declarations:
  - `print_address(unsigned long memaddr)`
  - `print_insn_powerpc(unsigned long insn, unsigned long memaddr)`
  - `print_insn_spu(unsigned long insn, unsigned long memaddr)`
- Fallback inline implementations under `!CONFIG_XMON_DISASSEMBLY` print the raw instruction as hex using `printf`.

## Control flow
- Preprocessor dispatch:
  - If `CONFIG_XMON_DISASSEMBLY` is enabled, callers use real external disassemblers.
  - Otherwise, inline stubs preserve the interface and degrade output to hexadecimal words.

## Dependencies
- Requires a `printf` implementation, provided in xmon builds by `nonstdio.h`.
- Tied to optional xmon disassembly objects declared in the xmon Makefile.

## Integration points
- Included by xmon code that wants architecture-neutral disassembly entry points.
- Bridges configuration differences so call sites do not need `#ifdef` guards.

## Risks
- Fallback stubs return `0`, unlike the real PowerPC implementation which returns instruction size; callers must know whether they depend on size semantics.
- The header assumes the xmon `printf` macro is already in scope when the inline stubs are compiled.

## Test/build signals
- Build signal is that both disassembly-enabled and disabled configurations compile.
- Runtime signal is human-visible output: mnemonic disassembly when enabled, hex words otherwise.
