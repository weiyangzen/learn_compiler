# Research: sources/llvm-project/flang-rt/lib/runtime/unit.cpp

## Purpose

`unit.cpp` implements common `ExternalFileUnit` record, positioning, transfer, endfile, backspace, direct-access, stream, and child-I/O behavior. It is the main state machine behind external Fortran file I/O, independent of whether the low-level file unit is real or pseudo.

## Important APIs/Data Structures

- Global default unit pointers `defaultInput`, `defaultOutput`, and `errorOutput` identify units 5, 6, and 0.
- `SwapEndianness` byte-swaps unformatted element data and record headers/footers when conversion is active.
- Core transfer methods include `Emit`, `Receive`, `GetNextInputBytes`, `ViewBytesInRecord`, and `FrameNextInput`.
- Record lifecycle methods include `BeginReadingRecord`, `FinishReadingRecord`, `AdvanceRecord`, `BackspaceRecord`, `BeginSequentialVariableUnformattedInputRecord`, and `BeginVariableFormattedInputRecord`.
- Positioning/endfile methods include `FlushOutput`, `Endfile`, `Rewind`, `SetPosition`, `Sought`, `SetStreamPos`, `Fseek`, `SetDirectRec`, `DoImpliedEndfile`, and templated `DoEndfile`.
- Child I/O support is implemented by `PushChildIo`, `PopChildIo`, `ChildIo::EndIoStatement`, and `ChildIo::CheckFormattingAndDirection`.

## Control Flow

Output uses `Emit` to validate fixed record length, reject writes after endfile, check direct-access `REC=`, extend the frame, blank-fill gaps, copy bytes, optionally swap endianness, update record positions, and mark pending writes. `AdvanceRecord` finalizes a record by padding direct records, writing sequential unformatted headers/footers, writing formatted line endings, committing writes, and updating record/endfile state.

Input uses `BeginReadingRecord` to reset EOF state and discover record length based on access/form. Direct access reads fixed-size records, sequential unformatted reads and validates length headers/footers, and formatted input scans for line terminators. `Receive` copies requested bytes from the frame and signals end or overrun errors when needed. `FinishReadingRecord` advances offsets and record numbers after a completed read.

Backspace validates that the file is sequential record-oriented, handles after-endfile and nonadvancing-input cases, then locates the prior record using fixed record length, unformatted footer/header data, or reverse scanning for formatted newlines.

Endfile and rewind paths perform implied endfile handling, update file/frame offsets, flush output, optionally truncate, and reset current record state. Stream and GNU `FSEEK` positioning convert one-based Fortran positions or whence-relative offsets into internal zero-based file positions.

## Dependencies

- `unit.h` defines `ExternalFileUnit`, `ChildIo`, state fields, and low-level virtual/file operations such as `ReadFrame`, `WriteFrame`, `Flush`, and `Truncate`.
- `io-error.h` supplies `IoErrorHandler` and `Iostat` codes.
- `lock.h`, `tools.h`, runtime memory functions, and `executionEnvironment` support synchronization, diagnostics, allocation, and truncation policy.
- Standard `<limits>` and `<utility>` support record-number sentinel values and byte swapping.

## Integration Points

- Higher-level formatted/unformatted I/O statement states call these methods to move data and records.
- Unit-map cleanup and STOP/END handling call `CloseUnit`, `FlushOutput`, and related unit operations that depend on this state machine.
- Default input reads flush default and error output before scanning formatted records, matching interactive terminal behavior.
- Direct-access, stream, sequential formatted, and sequential unformatted modes all converge here for positioning and record bookkeeping.
- Child I/O embeds internal I/O state within a parent I/O statement and validates matching formatting/direction.

## Risks

- Record/frame offset state is complex; missing a `BeginRecord`, `CommitWrites`, or `recordLength.reset()` can corrupt later reads, writes, backspaces, or endfile handling.
- Sequential unformatted files rely on matching 32-bit headers and footers; corrupt files and byte-order mistakes need careful error reporting and recovery.
- `FindLastNewline` starts at `str + length` and scans down to `str`, so callers must pass lengths that keep that pointer valid.
- Stream truncation behavior is controlled by `executionEnvironment.truncateStream` and may differ from other compilers.
- Direct-access operations require `REC=` before transfer; forgetting `SetDirectRec` produces runtime errors.
- Child I/O stack manipulation manually allocates and frees nodes and checks LIFO ordering at runtime.

## Test/Build Signals

- Tests should cover sequential formatted/unformatted reads and writes, direct access with missing and valid `REC=`, stream `POS=`, GNU `FSEEK`, `BACKSPACE`, `ENDFILE`, `REWIND`, nonadvancing I/O, and implied endfile behavior.
- Corrupt sequential unformatted files should test truncated headers, mismatched footers, and byte-swap diagnostics.
- Windows text line-ending behavior and terminal flushing should be covered on Windows-specific CI.
- Child I/O tests should verify formatted/unformatted and input/output direction mismatch `Iostat` results.
