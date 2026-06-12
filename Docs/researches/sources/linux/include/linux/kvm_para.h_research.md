# Research: sources/linux/include/linux/kvm_para.h

## Purpose
`kvm_para.h` is a small kernel wrapper around KVM paravirtual feature discovery. It exposes generic helpers that query architecture-provided KVM paravirtual feature and hint bitmaps.

## Important APIs/Data Structures
The file exports two inline helpers: `kvm_para_has_feature(unsigned int feature)` and `kvm_para_has_hint(unsigned int feature)`. Both test a bit in values returned by architecture functions declared through the included UAPI/arch paravirtual header.

## Control Flow
Callers pass a feature or hint index. The helper calls `kvm_arch_para_features()` or `kvm_arch_para_hints()`, shifts `1UL` by the requested bit, and returns whether that bit is present. There is no local state.

## Dependencies
The header includes `<uapi/linux/kvm_para.h>`, which provides ABI-visible feature identifiers and arch declarations. Actual feature values are architecture-specific.

## Integration Points
Guest kernel code and generic paravirtualized code can use these helpers to branch on KVM-provided features without duplicating bitmap tests. Architecture code supplies the backing feature and hint functions.

## Risks
The helpers assume the feature index fits within the width of `unsigned long`; callers must use valid KVM feature constants. Incorrect architecture bitmap values can enable unsupported paravirtual paths.

## Test/Build Signals
Build failures indicate missing architecture KVM paravirtual definitions. Runtime signals include guest boot under KVM, paravirtual clock/IPI/spinlock feature tests, and architecture-specific KVM guest selftests.
