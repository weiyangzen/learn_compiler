# Research: sources/libtool/build-aux/thanks-gen

## Purpose
This Perl filter formats contributor name/email records for acknowledgment output, while suppressing opted-out names and warning on duplicate contributor names.

## Important APIs/data structures
- Uses Perl `Encode` for UTF-8 decode/encode.
- Lexical hashes `%elide` and `%seen` track suppression directives and duplicate names.
- Input format is one UTF-8 line per contributor, split on `\0` into `($name, $email)`.

## Control flow
For each input line, the script decodes UTF-8 and splits the record into name and email. If the same name was previously marked with a leading `!`, the contributor is skipped. If the current name itself begins with `!`, it is recorded as an elision marker and not printed. Otherwise the script checks for duplicate names, warning when the same display name appears more than once, and prints a left-aligned 36-character UTF-8-safe formatted name followed by the email payload.

## Dependencies
- Perl with `Encode`.
- Upstream producer must emit NUL-separated `name\0email` records.

## Integration points
- Likely used in release or contributor-thanks generation pipelines where stable column alignment matters for multibyte names.
- The `!name` convention provides an upstream control channel for suppressing particular acknowledgments.

## Risks
- Duplicate detection keys only on display name, not email, so legitimate different people sharing a name produce warnings.
- The script warns on duplicate names but still only prints the first occurrence, which can silently drop distinct contributors.
- Input contract is specialized; malformed lines without NUL separators degrade the output structure.

## Test/build signals
- Warnings to stderr identify duplicate name collisions.
- Successful execution produces UTF-8 encoded, fixed-width formatted output suitable for downstream inclusion in docs or release notes.
