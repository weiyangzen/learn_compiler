# Research: sources/llvm-project/clang/test/PlatformSpecific/xrOS/Sema/infer-unavailable-from-missing-ios-availability-mapping.c

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/PlatformSpecific/xrOS/Sema/infer-unavailable-from-missing-ios-availability-mapping.c`
Purpose: verifies fallback behavior when no usable SDK settings are present or when a requested iOS version has no xrOS mapping. Integration role: guards both warning emission without SDK metadata and semantic unavailability when mapping is missing. Risks/study notes: the same source is run with and without `-isysroot`, so it documents that mapping logic is SDK-dependent rather than hardcoded.
