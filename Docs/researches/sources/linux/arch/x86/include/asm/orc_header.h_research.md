# Research: sources/linux/arch/x86/include/asm/orc_header.h

## Purpose
Defines the small ORC metadata header embedded in x86 objects so the kernel and tooling can confirm they agree on the ORC entry layout.

## Important APIs/Data Structures
- `ORC_HEADER` emits a `.orc_header` section containing `ORC_HASH`.

## Control Flow
- The macro expands to a used, 4-byte-aligned static byte array placed in `.orc_header`.

## Dependencies
- Depends on `asm/orc_hash.h` for the actual hash bytes, plus generic compiler/type annotations.

## Integration Points
- Used by ORC-unwind-capable objects so objtool and the kernel can detect mismatches in the ORC entry definition.

## Risks
- If the hash stops matching the ORC entry layout expected by tooling, unwind metadata can become unusable or misleading.

## Test/Build Signals
- The comment explicitly ties the header bytes to `scripts/orc_hash.sh`, which is the main build-process signal for how it is generated.
