# Research: sources/libunwind/src/coredump/_UPT_access_fpreg.c

## Purpose
Supplies floating-point register access for the coredump/UPT-style unwinding path, with current implementation only for s390x.

## Important APIs/Data Structures
Exports `_UCD_access_fpreg()`. It reads from `ui->fpregset`, specifically `fprs[]`, after validating the requested libunwind FP register number.

## Control Flow
Writes are rejected. On s390x the function bounds-checks `reg`, indexes the matching floating-point slot, and returns the value. On all other architectures it prints a not-implemented diagnostic and fails with `-UNW_EINVAL`.

## Dependencies
Depends on `_UCD_internal.h` for `UCD_info` and `elf_fpregset_t`, plus target register-number enums.

## Integration Points
Used as the `.access_fpreg` callback inside `_UCD_accessors`, so any target-specific unwind logic that needs FP register state reaches this implementation.

## Risks
Non-s390x coredump builds compile but do not provide FP unwinding support. That is acceptable for some backends but is an explicit functional gap.

## Test/Build Signals
Runtime validation should distinguish s390x success from expected failure on unsupported architectures. Core files with FP-preserved frames are the relevant test cases.
