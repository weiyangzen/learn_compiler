# Research: sources/gcc/libsanitizer/tsan/tsan_interface_ann.cpp

## Purpose
This file implements dynamic-annotation compatibility hooks and higher-level mutex annotation APIs. It translates annotation-style calls into ThreadSanitizer runtime events and maintains state for expected or benign races.

## Important APIs/Data Structures
- `ScopedAnnotation` wraps annotation callbacks with `FuncEntry`/`FuncExit` and post-checks for leaked checked mutexes.
- `ExpectRace` stores benign-race metadata: address range, source location, description, and hit/add counters.
- `DynamicAnnContext` owns the annotation mutex and intrusive list head for benign races.
- Exported annotation functions include `AnnotateHappensBefore/After`, benign-race registration, ignore scopes, thread naming, and low-level mutex hooks such as `__tsan_mutex_pre_lock`.
- Reporting support: `IsExpectedReport` consults the benign-race registry during report filtering.

## Control Flow
- `InitializeDynamicAnnotations` constructs the singleton context in static storage and initializes the benign-race list.
- Annotation entry points first check `flags()->enable_annotations` through `SCOPED_ANNOTATION`; disabled annotations become near-no-ops.
- Happens-before annotations map directly to `Release` and `Acquire`.
- Benign-race annotations allocate or update `ExpectRace` records under `dyn_ann_ctx->mtx`.
- Ignore annotations call `ThreadIgnoreBegin/End` or `ThreadIgnoreSyncBegin/End`.
- `__tsan_mutex_*` wrappers model external mutex implementations by bracketing real lock/unlock work with ignore regions and runtime mutex operations.
- `__tsan_check_no_mutexes_held` emits a `ReportTypeMutexHeldWrongContext` report when a thread exits a context while still holding tracked mutexes.

## Dependencies
- Runtime core from `tsan_rtl.h`, reports from `tsan_report.h`, allocator helpers from `tsan_mman.h`, flags from `tsan_flags.h`, and platform settings from `tsan_platform.h`.
- Sanitizer support code provides vectors, stack traces, placement new, and libc helpers.

## Integration Points
- Compatibility layers for Google-style dynamic annotations and some WebKit hooks land here.
- External lock implementations can use `__tsan_mutex_*` to expose locking semantics without depending on pthread interceptors.
- Report filtering consults `IsExpectedReport`, so this file participates in suppression-like behavior at report time.

## Risks
- Many annotation entry points are intentionally empty, so callers may assume semantics that are not actually modeled.
- Benign-race registration uses runtime allocation and a global lock; misuse in early-init or abnormal contexts could be fragile.
- The mutex hook protocol depends on callers pairing pre/post operations correctly, including ignore-region handoff during diverted execution.

## Test/Build Signals
- The explicit `enable_annotations` gate shows that annotation behavior is runtime-configurable and should be tested in both enabled and disabled modes.
- Comments mention special behavior for Apple platforms during reporting, which is a signal that lock ordering and symbolization have platform-specific coverage needs.

