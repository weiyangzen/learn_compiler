# Research: sources/linux/tools/include/linux/err.h

## Purpose
Implements kernel-style error-pointer encoding and tests for tools userspace.

## Important APIs/data structures
`MAX_ERRNO`, `IS_ERR_VALUE`, `ERR_PTR`, `PTR_ERR`, `IS_ERR`, `IS_ERR_OR_NULL`, `PTR_ERR_OR_ZERO`, and `ERR_CAST`.

## Control flow
Negative errno values are cast into high pointer values. Test helpers cast pointers to unsigned long and compare against the `-MAX_ERRNO` range; conversion helpers cast between pointer and long forms.

## Dependencies
Includes `linux/compiler.h`, `linux/types.h`, and `asm/errno.h`.

## Integration points
Used by kernel-derived tools APIs that return either valid pointers or encoded errno values.

## Risks
The encoding assumes high-address error values are invalid in userspace. Misusing normal high pointers as error pointers would produce false positives on unusual address layouts.

## Test/build signals
Unit tests should cover all helpers for null, valid pointers, `ERR_PTR(-EINVAL)`, and boundary errno values.
