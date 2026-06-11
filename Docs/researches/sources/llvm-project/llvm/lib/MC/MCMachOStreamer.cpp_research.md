# Research: sources/llvm-project/llvm/lib/MC/MCMachOStreamer.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCMachOStreamer.cpp`
`MCMachOStreamer` is the Mach-O object streamer and carries significant format policy: optional per-section linker-local labels, atom boundaries on visible labels, Darwin symbol-attribute semantics, data-region markers, build-version metadata, common/zerofill/TBSS handling, LOH/CGProfile collection, atom assignment during finish, and AddrSig section creation. Dependencies span Mach-O constants, `MCSymbolMachO`, `MCSectionMachO`, `MachObjectWriter`, and generic MC layout machinery. Integration role is the Mach-O counterpart to `MCELFStreamer`; risks include order-sensitive symbol semantics matching Darwin `as`, fragment-to-atom mapping correctness, deferred CG profile materialization, and special relocation/section-label behavior.
