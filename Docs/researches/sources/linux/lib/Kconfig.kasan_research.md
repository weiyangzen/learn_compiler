# Research: sources/linux/lib/Kconfig.kasan

## Purpose
This file defines Kernel Address Sanitizer configuration. KASAN detects dynamic memory safety bugs such as out-of-bounds accesses and use-after-free, with generic, software tag-based, and hardware tag-based modes.

## Important APIs and data structures
The important Kconfig symbols are architecture capability symbols (`HAVE_ARCH_KASAN`, `HAVE_ARCH_KASAN_SW_TAGS`, `HAVE_ARCH_KASAN_HW_TAGS`, `HAVE_ARCH_KASAN_VMALLOC`), compiler probes (`CC_HAS_KASAN_GENERIC`, `CC_HAS_KASAN_SW_TAGS`, `CC_HAS_WORKING_NOSANITIZE_ADDRESS`), the main `KASAN` menuconfig, mode symbols (`KASAN_GENERIC`, `KASAN_SW_TAGS`, `KASAN_HW_TAGS`), instrumentation choices (`KASAN_OUTLINE`, `KASAN_INLINE`), and feature/test symbols such as `KASAN_STACK`, `KASAN_VMALLOC`, `KASAN_KUNIT_TEST`, and `KASAN_EXTRA_INFO`.

## Control flow
Kconfig first checks architecture and compiler support before exposing `KASAN`. Once enabled, the user chooses one sanitizer mode and, for software modes, one instrumentation style. Additional options control stack instrumentation, vmalloc checking, KUnit testing, and richer allocation/free metadata reporting.

## Dependencies
KASAN depends on compiler sanitizer flags, architecture shadow/tagging support, `SYSFS`, and not using `SLUB_TINY`. Generic and software tag modes select `SLUB_DEBUG` and `CONSTRUCTORS`; all KASAN selects `STACKDEPOT_ALWAYS_INIT`. Some options are disabled by architecture policy, old GCC support, or Clang stack-usage concerns.

## Integration points
This file is sourced by `Kconfig.debug` under memory debugging. Its symbols drive compiler instrumentation and Makefile sanitizer settings across the tree. In this work item, `alloc_tag.c` has KASAN interactions for module tag shadow allocation and vmalloc unpoisoning, while `lib/Makefile` contains per-object sanitizer exclusions for special runtime objects.

## Risks
KASAN mode choice heavily affects memory use, performance, pointer representation, and compiler output. Software and hardware tag modes can expose pointer top-byte assumptions. Stack instrumentation can increase stack use, especially with Clang. Enabling vmalloc or extra metadata increases overhead and may change allocation layout.

## Test/build signals
Build signals are successful compiler-option detection and instrumented kernel builds for each supported mode. Runtime signals include KASAN reports for injected bugs and passing `KASAN_KUNIT_TEST` when enabled with KUnit and tracepoints.
