# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/internal-unit.h

## Purpose

`internal-unit.h` declares the runtime representation of Fortran internal I/O units backed by CHARACTER scalars or arrays rather than external files.

## Important APIs/Data Structures

- `InternalDescriptorUnit<Direction>` derives from `ConnectionState`.
- Constructors accept either a raw scalar buffer plus character count/kind or a `Descriptor`.
- APIs include `Emit`, `GetNextInputBytes`, `ViewBytesInRecord`, `AdvanceRecord`, `BackspaceRecord`, and `InquirePos`.
- A `StaticDescriptor<maxRank, true>` stores descriptor metadata for the backing character records.

## Control Flow

The unit maps each internal character element or array element to a current record. Output emits bytes into the current record, blank-filling as needed; input exposes bytes from the current record and advances/backspaces by record number.

## Dependencies

It depends on connection state, descriptor support, I/O error handling, type traits, and explicit template instantiations for input and output directions.

## Integration Points

Internal formatted and list-directed I/O statement states own an `InternalDescriptorUnit`. It provides the same connection and record-positioning surface that external I/O code uses, allowing shared formatting logic.

## Risks

Character kind and byte length must be tracked accurately. Internal output must blank-fill remaining record space, while input must detect record boundaries without external buffering. Descriptor-backed arrays require correct zero-based element mapping.

## Test/Build Signals

Tests should cover scalar and array internal I/O, kind 1/2/4 characters, record advancement and backspacing, position inquiry, output blank fill, and end-of-record behavior.
