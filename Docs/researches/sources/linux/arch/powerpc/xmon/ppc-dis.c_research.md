# Research: sources/linux/arch/powerpc/xmon/ppc-dis.c

## Purpose
This file provides the PowerPC instruction disassembler used by xmon when `CONFIG_XMON_DISASSEMBLY` is enabled. It is adapted from GNU binutils/GDB code and formats opcodes and operands according to the active CPU feature set.

## Important APIs/data structures
- Core helper functions:
  - `operand_value_powerpc()`: extracts and sign-extends operand fields, or delegates to operand-specific extractors.
  - `skip_optional_operands()`: suppresses trailing optional operands when they have default values.
  - `lookup_powerpc()`: scans opcode tables for a matching instruction in the current dialect.
- Public API:
  - `print_insn_powerpc(unsigned long insn, unsigned long memaddr)`
- External tables/types from `ppc.h`:
  - `struct powerpc_opcode`
  - `struct powerpc_operand`
  - `powerpc_opcodes`
  - `powerpc_operands`
  - `powerpc_num_opcodes`
  - `ppc_optional_operand_value()`
- CPU dialect bits:
  - base `PPC_OPCODE_PPC | PPC_OPCODE_COMMON`
  - optionally `PPC_OPCODE_64`, POWER4-9, HTM, ALTIVEC/ALTIVEC2, VSX/VSX3 depending on kernel config and CPU features

## Control flow
- `print_insn_powerpc()` builds the active dialect bitmask from build config and runtime CPU feature probes.
- It searches the opcode table with `lookup_powerpc()` and falls back to a wildcard dialect if needed.
- When a match exists, it prints the mnemonic and iterates operands:
  - skips FAKE operands
  - optionally suppresses optional operands
  - renders registers, relative/absolute addresses, CR fields, vector registers, or raw integers according to operand flags
  - manages comma/parenthesis formatting for load/store-style operands
- If no opcode matches, it prints `.long 0x...`.
- Returns the instruction size in bytes, currently `4` in all visible paths in this file.

## Dependencies
- Runtime CPU feature helpers: `cpu_has_feature()`, `CPU_FTR_TM`, `CPU_FTR_ALTIVEC`, `CPU_FTR_VSX`.
- Xmon print layer via `nonstdio.h`.
- Shared opcode metadata from `ppc.h` and related tables built via `ppc-opc.o`.
- Address printing callback `print_address()`.

## Integration points
- Exposes `print_insn_powerpc()` declared in `dis-asm.h`.
- Built only when `CONFIG_XMON_DISASSEMBLY` is enabled in the xmon Makefile.
- Reuses GNU disassembler tables rather than implementing a Linux-specific decoder from scratch.

## Risks
- Opcode lookup is a linear scan across the opcode table, which is fine for debugger use but not optimized.
- The file retains some scaffolding for short/VLE handling (`insn_is_short`) without visible enabling logic here, so future extensions need care.
- Correct disassembly depends on the opcode/operand tables matching the configured architecture generation and runtime feature bits.

## Test/build signals
- Build signal is successful linkage with `ppc-opc.o` and related headers.
- Runtime signal is xmon showing symbolic mnemonics/operands instead of raw hex when disassembly is enabled.
