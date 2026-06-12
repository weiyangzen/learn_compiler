# Research: sources/linux/include/linux/compiler_types.h

## Purpose
Centralizes kernel compiler type qualifiers, address-space annotations, compiler-specific include selection, sanitizer/noinstr attributes, flexible-array metadata helpers, diagnostics helpers, and compile-time assertion support.

## Important APIs/Data Structures
Important definitions include `auto` as `__auto_type` before C23, `BTF_TYPE_TAG()`, sparse address spaces `__user`, `__iomem`, `__percpu`, `__rcu`, `__force`, `ACCESS_PRIVATE()`, `__cold`, `__preserve_most`, `__retain`, `struct ftrace_branch_data`, `struct ftrace_likely_data`, `notrace`, `__naked`, kernel `inline`, `noinline_for_stack`, `noinline_for_tracing`, `__no_kasan_or_inline`, `__no_kcsan`, `__data_racy`, `__no_sanitize_or_inline`, `__assume`, `__counted_by`, `__counted_by_ptr`, `__nonstring_array`, `at_least`, `noinstr`, `__cpuidle`, randstruct annotations, `__nocfi`, `__alloc_size`, `__realloc_size`, `__struct_size`, `__member_size`, `__annotated`, `__flex_counter`, `asm_goto_output`, `asm_inline`, `__same_type`, scalar type helpers, `compiletime_assert()`, and diagnostic push/pop helpers.

## Control Flow
Compile-time conditionals select sparse-visible annotations, compiler-specific headers, architecture compiler overrides, sanitizer-aware inlining choices, and feature-dependent hardening attributes. No runtime flow is introduced beyond generated code attributes.

## Dependencies
It includes `compiler-context-analysis.h`, `compiler_attributes.h`, either `compiler-clang.h` or `compiler-gcc.h`, optional `asm/compiler.h`, and relies on many config symbols for BTF, randstruct, CFI, sanitizer, LTO, function alignment, and counted-by support.

## Integration Points
This header is normally force-included in kernel C compilation and underpins nearly all other kernel headers. It connects sparse, BTF, sanitizer tooling, objtool/noinstr validation, ftrace, KCFI, randstruct, FORTIFY/object-size logic, and compiler diagnostics.

## Risks
Because it defines global type and attribute vocabulary, regressions are system-wide. Address-space annotations must match sparse expectations. Sanitizer and `noinstr` attributes must prevent illegal instrumentation in entry/idle/RCU paths. Layout hardening attributes can affect ABI-sensitive structs.

## Test/Build Signals
Coverage requires GCC, Clang, sparse, BTF, randstruct, CFI, LTO, KASAN, KCSAN, KMSAN, and objtool/noinstr builds. Build failures in common headers, unexpected instrumentation warnings, or object-size/counting diagnostics indicate issues.
