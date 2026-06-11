# Research: sources/llvm-project/llvm/include/llvm/TargetParser/Triple.h

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/Triple.h`
Purpose/role: LLVM’s core normalized target-triple abstraction, covering architecture, OS, environment, object format, version parsing, and many convenience predicates. Important symbols/configuration: large enums (`ArchType`, `SubArchType`, `VendorType`, `OSType`, `EnvironmentType`, `ObjectFormatType`) define the canonical vocabulary, while methods span normalization (`normalize`), string decomposition, platform predicates (`isRISCV`, `isOSLinux`, `isPPC64ELFv2ABI`, etc.), variant construction, compatibility checks, and layout/exception defaults. Dependencies/integration: nearly every target parser header depends on `Triple`; it is a central integration point for frontend flags, ABI selection, object format defaults, and target-specific policy branches. Risks/study notes: this API encodes a lot of policy, not just parsing, so enum additions or predicate changes can have wide behavioral impact; many helpers are subtly ABI-sensitive, especially version-based OS/environment checks and endianness/arch-variant transforms.
