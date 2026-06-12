# Research: sources/linux/usr/include/headers_check.pl

## Purpose
Perl helper that validates exported UAPI headers for problematic include patterns and leakage of kernel-only constructs.

## Important APIs/data structures
The script scans header contents and reports warnings/errors according to header-check rules.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
Invoked by the `usr/include/Makefile` header-check target over generated/staged headers.

## Dependencies
Requires Perl and the staged UAPI header files selected by kbuild.

## Integration points
Part of the kernel UAPI header validation path.

## Risks
Checks are pattern-based and may need updates as header conventions evolve.

## Test/build signals
Successful `headers_check` run exits cleanly with no reported header violations.
