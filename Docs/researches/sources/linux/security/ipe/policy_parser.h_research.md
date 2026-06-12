# Research: sources/linux/security/ipe/policy_parser.h
## Purpose
This header exposes IPE policy parser entry points.

## Important APIs/Data Structures
- Declares `ipe_parse_policy()` for populating `struct ipe_policy::parsed` from policy text.
- Declares `ipe_free_parsed_policy()` for parsed tree cleanup.

## Control Flow
No executable control flow is present.

## Dependencies
It relies on policy structures from `policy.h`, which include callers generally include before this header.

## Integration Points
`policy.c` is the main consumer for parsing and freeing. Parser KUnit tests indirectly exercise these APIs through `ipe_new_policy()`.

## Risks
The header does not include `policy.h` itself, so include ordering matters for standalone consumers. Prototype changes must remain synchronized with policy lifecycle code.

## Test/Build Signals
Successful IPE builds and parser KUnit tests validate this interface.
