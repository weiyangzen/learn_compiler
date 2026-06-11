# Research: sources/llvm-project/llvm/lib/MC/MCELFStreamer.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCELFStreamer.cpp`
`MCELFStreamer` is the ELF object-stream emission backend layered on `MCObjectStreamer`. Key responsibilities include initial section setup, TLS-aware label typing, section/group changes, ELF symbol attributes/bindings/visibility/type handling, `.comm`/`.lcomm`, `.ident`, CG profile section synthesis, GNU attribute section emission, optional LFI note emission, and final frame/object flushing. Dependencies include ELF constants, `MCSymbolELF`, `MCSectionELF`, `ELFObjectWriter`, `MCAssembler`, and `MCLFI`; risks cluster around GNU-as compatibility rules for binding/type changes, temporary-symbol rewriting during CG profile finalization, and format-specific side effects in `finishImpl()`.
