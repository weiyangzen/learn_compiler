# Research: sources/llvm-project/llvm/lib/MC/MCLFI.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCLFI.cpp`
This is the MC entrypoint for LFI-specific behavior. `initializeLFIMCStreamer()` checks the LFI triple, looks up the target, optionally constructs a target `MCLFIRewriter` from fresh `MCRegisterInfo`/`MCInstrInfo`, and attaches it to the streamer; `emitLFINoteSection()` emits an ELF note in a COMDAT group identifying LFI objects, currently only for `aarch64`. Integration role is opt-in object tagging and instruction rewriting; risks are target/arch restriction, command-line controlled rewriting (`-lfi-enable-rewriter`), and fatal failure on unsupported LFI architectures.
