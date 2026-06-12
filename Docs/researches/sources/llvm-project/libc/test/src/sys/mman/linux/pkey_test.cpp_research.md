# Research: sources/llvm-project/libc/test/src/sys/mman/linux/pkey_test.cpp

## Purpose
Documents the LLVM libc unit test for `mmap, munmap, pkey_alloc, pkey_free, pkey_get, pkey_mprotect, pkey_set`. The file verifies Linux/POSIX syscall wrapper behavior, errno propagation, and resource lifecycle handling through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `mmap, munmap, pkey_alloc, pkey_free, pkey_get, pkey_mprotect, pkey_set`.
- Test cases: `LlvmLibcProtectionKeyTest.MProtectWithPKeyDisablesWrite`, `LlvmLibcProtectionKeyTest.PKeySetChangesAccessRights`, `LlvmLibcProtectionKeyTest.FallsBackToMProtectForInvalidPKey`, `LlvmLibcProtectionKeyTest.ExhaustedKeysFailsWithENOSPC`, `LlvmLibcProtectionKeyTest.Accessors`, `LlvmLibcProtectionKeyTest.AccessorsErrorForInvalidValues`.
- Fixtures/helpers/data structures: `LlvmLibcProtectionKeyTest LIBC_NAMESPACE::testing::ErrnoCheckingTest`, `class PKeyGuard`, `class MMapPageGuard`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::mmap`, `LIBC_NAMESPACE::munmap`, `LIBC_NAMESPACE::pkey_alloc`, `LIBC_NAMESPACE::pkey_free`, `LIBC_NAMESPACE::pkey_get`, `LIBC_NAMESPACE::pkey_mprotect`, `LIBC_NAMESPACE::pkey_set`.

## Control Flow
The test binary runs independent cases: LlvmLibcProtectionKeyTest.MProtectWithPKeyDisablesWrite, LlvmLibcProtectionKeyTest.PKeySetChangesAccessRights, LlvmLibcProtectionKeyTest.FallsBackToMProtectForInvalidPKey, LlvmLibcProtectionKeyTest.ExhaustedKeysFailsWithENOSPC, LlvmLibcProtectionKeyTest.Accessors, LlvmLibcProtectionKeyTest.AccessorsErrorForInvalidValues. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `hdr/errno_macros.h`, `hdr/signal_macros.h`, `hdr/sys_mman_macros.h`, `hdr/types/size_t.h`, `src/sys/mman/mmap.h`, `src/sys/mman/munmap.h`, `src/sys/mman/pkey_alloc.h`, `src/sys/mman/pkey_free.h`, `src/sys/mman/pkey_get.h`, `src/sys/mman/pkey_mprotect.h`, `src/sys/mman/pkey_set.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `test/UnitTest/LibcTest.h`, `... plus 2 more`.
- Direct target/helper calls: `LIBC_NAMESPACE::mmap`, `LIBC_NAMESPACE::munmap`, `LIBC_NAMESPACE::pkey_alloc`, `LIBC_NAMESPACE::pkey_free`, `LIBC_NAMESPACE::pkey_get`, `LIBC_NAMESPACE::pkey_mprotect`, `LIBC_NAMESPACE::pkey_set`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/mman/linux`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- memory mapping tests depend on page alignment, permissions, and Linux-specific mmap behavior.

## Test/Build Signals
- Assertion surface: EXPECT_THAT, EXPECT_EQ, ASSERT_NE.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.
- Uses `ErrnoSetterMatcher` `Succeeds`/`Fails` matchers for return-value and errno validation.
