# Research: sources/gcc/libgo/mksigtab.sh

## Purpose
This script generates the runtime signal-disposition table `sigtab.go` from `gen-sysinfo.go`. It lets libgo build a compile-time array containing only the signals actually defined on the current platform while still assigning Go-specific handling flags and descriptions.

## Important APIs/Data Structures
The main generated artifact is `var sigtable = [...]sigTabT{...}`. Internally the helper functions `addsig` and `checksig` consult `_SIG*` constants in `gen-sysinfo.go`, deduplicate aliases via `SIGLIST`, and assign flag combinations such as `_SigNotify`, `_SigThrow`, `_SigPanic`, `_SigSetStack`, and `_SigUnblock`.

## Control Flow
The script writes a Go preamble, emits always-present Unix signal entries, conditionally emits optional signals only if constants exist, reserves special Linux signal numbers 32 through 34, computes the effective `nsig` range with AIX and realtime-signal special handling, and then fills any remaining entries with default placeholders.

## Dependencies
It depends on `gen-sysinfo.go`, shell utilities, and environment values like `GOOS`. The logic assumes the sysinfo generator uses stable naming for signal constants and aliases.

## Integration Points
The generated table is consumed by the runtime signal subsystem to decide which signals panic, notify, kill, or should stay unblocked. This is one of the key bridges between platform header extraction and Go runtime signal policy.

## Risks
Signal numbering and aliases vary widely by libc and kernel, so the deduplication and fallback logic must stay correct across ports. The comments already expose maintenance pressure from glibc, musl, AIX, and MIPS alias quirks, which means silent semantic drift is possible if the platform landscape changes.

## Test/Build Signals
The practical signal is generated output or a successful build step that consumes this script without mismatches.
