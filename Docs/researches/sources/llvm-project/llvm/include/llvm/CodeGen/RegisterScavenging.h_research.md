# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegisterScavenging.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegisterScavenging.h`
Declares `RegScavenger`, which tracks live physregs inside a block and can spill/reload one temporarily. Important APIs are block entry/backward traversal, availability queries, scavenging slot management, `scavengeRegisterBackwards`, `setRegUsed`, and free helper `scavengeFrameVirtualRegs`; dependencies include `LiveRegUnits`, MRI, MBB/MI, TRI/TII, and lane masks. Integration role: late codegen utility for frame-index elimination and other post-RA situations needing a scratch register. Risks/study notes: behavior is block-local, external spill management must keep `ScavengedInfo` synchronized via `assignRegToScavengingIndex`, and scavenging can fail when `AllowSpill=false`.
