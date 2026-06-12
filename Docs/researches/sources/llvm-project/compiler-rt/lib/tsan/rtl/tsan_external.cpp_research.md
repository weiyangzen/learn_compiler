# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_external.cpp

## Purpose
Implements TSan external race-reporting tags and APIs for non-C/C++ runtimes or libraries to describe custom object races.

## Important APIs/Data Structures
Important state includes `TagData`, `registered_tags`, `used_tags`, `GetObjectTypeFromTag`, `GetReportHeaderFromTag`, `TagFromShadowStackFrame`, and external C APIs for registering/assigning/read/write tags.

## Control Flow
User code registers a tag, optionally updates its report header, assigns it to allocator metadata, and reports external reads/writes. The runtime records the tag as synthetic stack frames around a one-byte memory access so reports can recover object type/header.

## Dependencies
Depends on TSan RTL, pointer-auth stripping, allocator metadata, libignore/interceptors when not building Go, and sanitizer atomics/strings.

## Integration Points
Integrates Swift’s built-in tag and user-defined external race reporting with normal TSan memory access detection and report formatting.

## Risks
Tag values are capped by `kExternalTagMax`; header replacement uses atomic exchange and frees the old string. Shadow-stack tag encoding assumes the frame PC falls within the tag-data array.

## Test/Build Signals
Build signal is exported external API symbols outside Go. Runtime signal is custom report headers/object types in TSan reports.
