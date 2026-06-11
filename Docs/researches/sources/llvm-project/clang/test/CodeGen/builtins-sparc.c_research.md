# Research: sources/llvm-project/clang/test/CodeGen/builtins-sparc.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-sparc.c`
- Purpose: SPARC/SPARC64 target builtin test covering EH register numbers and return-address extraction adjustment.
- Important setup: requires `sparc-registered-target`; separate runs for `sparc` and `sparc64`, with `CHECK-V9` for 64-bit expectations.
- Important symbols: `test_eh_return_data_regno()` checks registers `24` and `25`; `test_extract_return_address()` and `test_extract_struct_return_address()` verify `__builtin_extract_return_addr(__builtin_return_address(0))` adds the proper SPARC-specific byte offset.
- Dependencies/integration: exercises target ABI hooks for EH data registers and return-address normalization, including a struct-return path.
- Risks/study notes: the offset differs by case: plain return-address extraction is checked at `+8`, while the struct-return case distinguishes 32-bit (`+12`) from V9 (`+8`). That asymmetry is the key target-specific detail here.
