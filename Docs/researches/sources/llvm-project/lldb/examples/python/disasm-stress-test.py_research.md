# Research: sources/llvm-project/lldb/examples/python/disasm-stress-test.py

## Purpose
This standalone script stress-tests LLDB's disassembler for a target architecture by generating instruction byte sequences, asking `SBTarget.GetInstructions` to decode them, and logging the result. It can run exhaustive sequential byte patterns or an unbounded random stream.

## Important APIs/Data Structures
Command-line arguments require `--arch` and `--bytes`; optional flags control random mode, start value, skip interval, logging, ETA output, and LLDB framework path. `SequentialInstructionProvider` enumerates fixed-width instruction integers in big-endian byte order. `RandomInstructionProvider` reads bytes from `/dev/random`.

The script creates an `SBDebugger`, an architecture-only `SBTarget`, a dummy `SBAddress`, and repeatedly calls `target.GetInstructions(fake_address, inst_bytes)`.

## Control Flow
Argument parsing happens at import-time. The script configures `sys.path` to find LLDB, creates the debugger/target, chooses a provider, optionally initializes timing counters, then loops over provider output. Each byte sequence is logged, decoded to an instruction list, and the first instruction description is written to the log stream.

## Dependencies
It depends on Python standard modules plus LLDB's Python API. On macOS without `--lldb`, it shells out to `xcrun -find lldb` and assumes the old Xcode LLDB.framework layout. Random mode depends on `/dev/random`.

## Integration Points
This is not an LLDB command module; it is run directly from the shell after pointing Python at LLDB. It integrates with LLDB through `SBDebugger.Create`, `CreateTargetWithFileAndArch`, and disassembler APIs.

## Risks
Python 3 iterator protocol is incomplete because providers define `next` but not `__next__`, so `for inst_bytes in instruction_provider` will fail unless adapted. `RandomInstructionProvider` opens `/dev/random` in text mode and assigns one-character strings to `bytearray` entries, which is also incompatible with Python 3. Exhaustive ranges grow as `2 ** (8 * byte_width)` and can be impractical. The macOS path detection uses bytes from `check_output` with a string regex.

## Test/Build Signals
There are no automated tests. Smoke validation is running a tiny sequential range after fixing iterator compatibility, for example with a low byte width/large skip, and confirming LLDB returns instruction descriptions or invalid-instruction markers without crashing.
