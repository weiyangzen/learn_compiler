# Research: sources/linux/tools/testing/selftests/bpf/progs/strobemeta_bpf_loop.c

## Purpose

This wrapper configures the shared `strobemeta.h` program for a verifier/build variant. It sets `STROBE_MAX_INTS`, `STROBE_MAX_STRS`, `STROBE_MAX_MAPS`, `STROBE_MAX_MAP_ENTRIES`, and feature macros such as `USE_BPF_LOOP` before including the common implementation.

## Important APIs/Data Structures

- Compile-time configuration/macros visible in the file include `STROBE_MAX_INTS=2`, `STROBE_MAX_STRS=25`, `STROBE_MAX_MAPS=100`, `STROBE_MAX_MAP_ENTRIES=20`, `USE_BPF_LOOP=#include "strobemeta.h"`.

## Control Flow

- Compilation starts in this wrapper, which defines Strobelight capacity and loop-mode macros, then includes `strobemeta.h`; the included header provides the actual raw tracepoint program and metadata readers.
- The selected macro set changes verifier shape: map count and loop strategy alter how many metadata slots are walked and whether iteration is unrolled, left as bounded loops, or handled via `bpf_loop`.

## Dependencies

- Direct includes: `strobemeta.h`.

## Integration Points

- Integrates with the Strobelight selftest by sharing `strobemeta.h` between several capacity/loop strategy wrappers.

## Risks

- Metadata bounds are controlled by compile-time macros; increasing map/string counts can exceed verifier instruction, stack, or loop limits.
- User-memory reads and TLS address calculation must remain guarded so invalid application pointers do not make the program unverifiable.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: perf-event samples should contain stack IDs and compact metadata matching the configured integer/string/map capacities.
