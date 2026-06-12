# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_defs.h

## Purpose
Defines core TSan constants, type aliases, access flags, metadata structures, and build-configuration consistency hooks.

## Important APIs/Data Structures
Important definitions include `Sid`, `Epoch`, shadow/meta sizing constants, `AccessType` flags, `MBlock`, `ExternalTag`, mutex type IDs, `MD5Hash`, and utility templates.

## Control Flow
There is little runtime flow; helper functions increment/check epochs, round values, mask low bits, and force a build-consistency symbol reference.

## Dependencies
Depends on sanitizer internal defs/libc/mutex and UBSan platform macros; optionally includes SSE headers for vectorized builds while avoiding standard headers.

## Integration Points
This header is foundational for nearly every TSan runtime component and fixes shadow layout and metadata contracts.

## Risks
Changing constants affects memory mapping, trace encoding, allocator metadata, and ABI expectations. `MBlock` stores tags in 16 bits, constraining external tag ranges.

## Test/Build Signals
Build signal is successful inclusion across all TSan sources with consistent debug/release definitions. Runtime signal is stable shadow/meta behavior and metadata sizes.
