# Research: sources/gcc/libgcobol/io.h

## Purpose

`io.h` defines the file status vocabulary used by libgcobol runtime I/O code. It does not implement I/O itself; instead, it codifies the COBOL file-status taxonomy as enums and exposes the helper used to translate runtime/OS failures into those status codes.

The header is effectively the shared contract between low-level file handling code, error mapping code in `io.cc`, and any runtime or generated code that needs to interpret file status values.

## Important APIs and Data Structures

### `enum file_high_t`

This enum captures the high-order COBOL file-status classes:

- `FhSuccess = 0`
- `FhAtEnd = 1`
- `FhInvKey = 2`
- `FhOsError = 3`
- `FhLogicError = 4`
- `FhImplementor = 9`

These values align with the leading digit of a COBOL file status.

### `enum file_status_t`

This enum expands the high-level classes into concrete status values. Examples:

- Success class: `FsSuccess`, `FsDupRead`, `FsRecordLength`, `FsUnavail`, `FsNotaTape`
- At-end class: `FsEofSeq`, `FsEofRel`
- Invalid-key class: `FsKeySeq`, `FsDupWrite`, `FsNotFound`, `FsEofWrite`
- OS/permanent-error class: `FsOsError`, `FsNameError`, `FsBoundary`, `FsNoFile`, `FsNoAccess`, `FsCloseLock`, `FsWrongType`
- Logic-error class: `FsLogicErr`, `FsIsOpen`, `FsCloseNotOpen`, `FsNoRead`, `FsBoundWrite`, `FsReadError`, `FsReadNotOpen`, `FsNoWrite`, `FsNoDelete`
- Implementor-defined class: `FsWrongThread`, `FsPassword`, `FsLogicOther`, `FsNoResource`, `FsIncomplete`, `FsNoDD`, `FsVsamOK`, `FsBadEnvVar`
- Sentinel: `FsErrno = 1000000`

The enum values are computed as `(high_digit * 10) + low_digit`, preserving the COBOL two-digit encoding in integer form. `FsErrno` is intentionally outside that range and serves as a request to derive the real value from `errno`.

### Macro and function declaration

- `#define FhNotOkay FsEofSeq`
  - Comment indicates values less than 10 mean the data are valid. This macro appears to define the threshold where statuses stop representing normal/success outcomes.

- `extern "C" file_status_t __gg__file_status_word(enum file_status_t status, int error_number);`
  - Declares the mapping function implemented in `io.cc`.

## Control Flow

There is no executable control flow in the header, but the encoded design implies the expected runtime flow:

1. I/O code identifies either a concrete COBOL status or a raw OS failure.
2. If the failure is OS-derived, it can pass `FsErrno` plus `errno` into `__gg__file_status_word`.
3. The resulting `file_status_t` can be stored in the COBOL-visible file status field.

The lengthy file-level comment also serves as a semantic lookup table for the meaning of each high/low status combination.

## Dependencies

The header is self-contained aside from normal preprocessor inclusion mechanics:

- Include guard `IO_H_`
- No standard library includes required by the declarations shown

Its real dependency is conceptual: the rest of the runtime must interpret these numeric codes consistently.

## Integration Points

- Included by `io.cc` for implementation of status mapping.
- Expected to be included by file open/read/write/rewrite/delete code in libgcobol.
- Acts as shared ABI surface because `file_status_t` appears in an `extern "C"` function signature.
- The status values likely feed directly into COBOL `FILE STATUS` data items or equivalent runtime bookkeeping.

## Risks

- Because the enum encodes semantic status meanings as integers, any renumbering would be ABI- and behavior-breaking.
- `FsErrno` is a sentinel mixed into the same enum as real status values. Callers must know that it is not a valid final status.
- `FhNotOkay` is defined as `FsEofSeq`; the meaning of “not okay” depends on callers correctly interpreting the threshold and COBOL semantics around EOF versus hard failure.
- The header comment and actual enum values must stay synchronized. Divergence would be easy to introduce because the comment is long and manually maintained.

## Test/Build Signals

- The header should compile cleanly in both C and C++ contexts that accept the `extern "C"` form used here.
- There are no compile-time assertions checking enum uniqueness or range layout.
- The main build signal is that other runtime modules can include this header and link against `__gg__file_status_word` successfully.
