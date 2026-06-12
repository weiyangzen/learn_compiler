# Research: sources/linux/kernel/sched/rq-offsets.c

## Purpose

This small build helper emits compile-time offsets for fields in `struct rq`. It defines `COMPILE_OFFSETS`, includes scheduler internals, and uses kbuild's `DEFINE()` mechanism to publish `RQ_nr_pinned`.

## Important APIs/Data Structures

- `COMPILE_OFFSETS` selects offset-generation behavior in included headers.
- `DEFINE(RQ_nr_pinned, offsetof(struct rq, nr_pinned))` emits the offset of `struct rq::nr_pinned`.
- `main()` is the conventional kbuild offsets entry point.

## Control Flow

There is no kernel runtime flow. During a build step, this translation unit is compiled or processed by kbuild tooling. The only statement in `main()` emits the offset definition and returns zero implicitly through normal C `main` completion behavior in the build context.

## Dependencies

The file includes `linux/kbuild.h`, `linux/types.h`, and `sched.h`. It depends on `struct rq` being visible when `COMPILE_OFFSETS` is defined and on kbuild scripts that parse the generated assembly or output from `DEFINE()`.

## Integration Points

Generated offsets are consumed by low-level code that needs scheduler runqueue field offsets without including full C structure definitions, commonly assembly or generated-header users. In this file's current form, the integration surface is specifically the `nr_pinned` field.

## Risks

If `struct rq` layout changes or `nr_pinned` is renamed, this build helper fails or emits a stale symbol name. Because it includes scheduler internals with `COMPILE_OFFSETS`, header changes must preserve compatibility with offset-generation builds. Runtime tests will not catch failures here; the build system is the main guard.

## Test/Build Signals

The key signal is successful generation of the offsets header or assembly output during kernel build. A compile failure here points to missing includes, an unavailable `struct rq`, a renamed field, or kbuild `DEFINE()` incompatibility.
