# Research: sources/linux/tools/perf/util/dump-insn.h

## Purpose
This header declares a small instruction-dump interface used to format sampled instruction bytes and classify unconditional branches.

## Important APIs/data structures
- `MAXINSN` sets the maximum instruction byte length handled by this interface, matching the common x86 maximum of 15 bytes.
- `struct perf_insn` carries caller-initialized context: thread, machine, CPU mode, 64-bit mode, and CPU number, plus a temporary output buffer.
- `dump_insn()` formats instruction bytes at an IP and can return the decoded length through `lenp`.
- `arch_is_uncond_branch()` checks whether a byte sequence is an unconditional branch, with an x86-64 mode flag.

## Control flow
Callers populate `struct perf_insn` with the current sample/thread/machine context, pass an IP and byte buffer to `dump_insn()`, and consume the returned string plus optional length. Branch classification is a separate helper for code that only needs control-flow identification.

## Dependencies
The header includes Linux integer types and forward-declares `struct thread`; it also references `struct machine` without declaring it locally, so including contexts must already provide or tolerate that declaration. Implementations are architecture-specific elsewhere.

## Integration points
The interface is likely used by sample display, scripting, or branch analysis paths that have instruction bytes from perf samples or DSO reads. It sits near disassembly support but exposes a lighter-weight byte-dump/classification contract than full symbol annotation.

## Risks
`MAXINSN` is architecture-biased; non-x86 implementations must ensure buffers and lengths are interpreted safely. `struct perf_insn::out` is a fixed 256-byte scratch buffer, so implementations must use bounded formatting. The missing local forward declaration for `struct machine` can make include order significant.

## Test/build signals
Build tests should include this header from a minimal translation unit to catch declaration dependencies. Functional tests should cover short buffers, maximum-length instructions, invalid bytes, x86-64 versus non-x86 branch classification, and correct `lenp` updates.
