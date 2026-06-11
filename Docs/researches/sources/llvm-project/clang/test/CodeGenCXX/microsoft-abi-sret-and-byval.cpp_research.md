# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-sret-and-byval.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-sret-and-byval.cpp`
Purpose: covers MS ABI decisions for returning/passing aggregates by register, `sret`, `byval`, `dead_on_return`, and `inalloca`, contrasted with i386 Linux ABI behavior. Important symbols are the size/semantic probes (`Small`, `Medium`, `Big`, ctor/dtor/vftable/private-member variants), the member-function cases in `Class`, and the CHECK prefixes for Win32, WoA, Win64, and WoA64. Integration role: this is a broad executable spec for Clang’s ABI classifier and cleanup generation, including destruction ownership for by-value params; risks cluster around target-specific calling convention drift and hidden-return-pointer placement, and study should focus on where “small enough for registers” loses to non-triviality, vftables, references, or ARM64 Windows special cases.
