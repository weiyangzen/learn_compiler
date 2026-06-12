# Research: sources/linux/drivers/gpu/drm/i915/i915_iosf_mbi.h

## Purpose
This header abstracts IOSF MBI availability so i915 code can compile on architectures or configurations without the x86 IOSF MBI implementation.

## Important APIs and Data Structures
When `CONFIG_IOSF_MBI` is enabled, it includes `<asm/iosf_mbi.h>`. Otherwise it defines PMIC bus access notification constants, forward-declares `struct notifier_block`, and provides no-op `iosf_mbi_punit_acquire()`, `iosf_mbi_punit_release()`, `iosf_mbi_assert_punit_acquired()`, plus notifier register/unregister stubs returning success.

## Control Flow
All behavior is compile-time selected. The fallback path does not serialize or notify anything; it simply lets generic code paths build.

## Dependencies
The real path depends on architecture IOSF MBI support. The stub path depends only on the notifier type being used opaquely.

## Integration Points
Callers that need P-unit or PMIC bus coordination can include this header without scattering `#ifdef CONFIG_IOSF_MBI` through i915 code.

## Risks
The stubbed register/unregister functions return `0`, so higher-level code may believe notification support exists when it is actually inert. That is acceptable only when the hardware/configuration cannot require IOSF coordination.

## Test/Build Signals
Build matrix coverage should include x86 with IOSF MBI and non-IOSF configurations. Runtime validation belongs to platforms that depend on PMIC/P-unit access ordering.
