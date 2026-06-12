# Research: sources/linux/tools/testing/selftests/kvm/x86/xcr0_cpuid_test.c

## Purpose
This test verifies that KVM reports a sane initial XCR0 and enforces CPUID-derived XFEATURE support. It checks architectural dependency rules and `XSETBV` acceptance/rejection.

## Important APIs/Data Structures
The test uses `xgetbv()`, `xsetbv_safe()`, `this_cpu_supported_xcr0()`, and XFEATURE masks for FP, SSE, YMM, MPX, AVX-512, AMX tile state, and PKRU-style bundled features.

## Control Flow
Guest code enables CR4.OSXSAVE, reads initial and supported XCR0, asserts they match, validates feature dependencies, successfully writes FP-only and full supported XCR0, then tries setting every unsupported bit and expects `#GP`. Host runs until `UCALL_DONE` or reports guest assertion.

## Dependencies
The test requires XSAVE support and selftest exception-string helpers.

## Integration Points
It integrates CPUID xfeature enumeration, initial vCPU XCR0 setup, and KVM's `XSETBV` validation path.

## Risks
Bundled features such as MPX, AVX-512, and AMX must be all-or-none for practical XSETBV usability. Future xfeatures may require adding new dependency checks.

## Test/Build Signals
Success is guest completion. Failures identify unsupported bits that did not fault or dependency masks that are inconsistent.
