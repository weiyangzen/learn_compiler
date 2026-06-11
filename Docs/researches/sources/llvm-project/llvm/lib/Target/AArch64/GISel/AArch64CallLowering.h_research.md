# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64CallLowering.h

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64CallLowering.h`
- Declares the `AArch64CallLowering` target specialization of `CallLowering`.
- Public surface matches the major ABI hooks: `lowerReturn`, `canLowerReturn`, `fallBackToDAGISel`, `lowerFormalArguments`, `lowerCall`, tail-call eligibility, `supportSwiftError`, and `isTypeIsValidForThisReturn`.
- Private API exposes the main internal decomposition: vararg register saving, tail-call lowering, caller/callee ABI compatibility checks, and outgoing-arg tail-call checks; `RegHandler`/`MemHandler` typedefs appear reserved for internal helper shaping.
- Study note: the header is a useful map of which ABI decisions are target-specific versus inherited from generic GlobalISel call-lowering infrastructure.
