# Research: sources/linux/include/net/gue.h

## Purpose
Defines Generic UDP Encapsulation header layout, standard/private option flags, option length helpers, and flag validation.

## Important APIs/Data Structures
`struct guehdr` models version, control bit, header length, protocol/control type, and standard flags. Constants define the private flag option (`GUE_FLAG_PRIV`), private option length, remote checksum private flag, and accepted flag masks.

## Control Flow
`validate_gue_flags()` checks for unknown standard flags, verifies that required standard option length fits `optlen`, optionally reads the private flags word from the end of the standard private option, rejects unknown private flags, and verifies private option length. Length helper functions currently return fixed lengths for standard private flags and zero for private flag payloads.

## Dependencies
Depends on byte order bitfield definitions and Linux integer types.

## Integration Points
Used by GUE and FOU encapsulation/decapsulation code to interpret UDP tunnel headers and validate optional remote checksum metadata.

## Risks
The validator reads a private flags word by computed offset, so callers must ensure the header and option bytes are safely accessible. New flags must update masks and length helpers together. Bitfield layout is endian-dependent.

## Test/Build Signals
Signals include acceptance of valid no-option and private-option GUE headers, rejection of unknown flags or too-short option areas, and remote checksum option interoperability.
