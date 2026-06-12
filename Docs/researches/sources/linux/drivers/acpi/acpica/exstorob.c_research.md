# Research: sources/linux/drivers/acpi/acpica/exstorob.c

## Purpose
Contains the concrete value-copy routines for buffer-to-buffer and string-to-string stores. These are the leaf helpers used after higher-level store logic has already decided the destination type.

## Important APIs/Data Structures
- `acpi_ex_store_buffer_to_buffer`
- `acpi_ex_store_string_to_string`
- Both operate directly on `union acpi_operand_object` buffer/string members and object flags such as `AOPOBJ_STATIC_POINTER`.

## Control Flow
Both routines short-circuit self-assignment. Buffer stores allocate a new backing allocation only when the target length is zero or the target points at static storage, otherwise they zero-fill the existing target buffer and copy the source, truncating only if the source is larger than the target allocation. String stores either reuse the existing mutable target buffer when the new string fits or free/replace the old allocation when it does not; static pointers are never freed and force allocation of fresh owned storage. Each routine updates destination length and, for buffers, normalizes ownership flags after the copy.

## Dependencies
Only depends on `accommon.h` and `acinterp.h`, plus ACPICA allocation/memory helper macros.

## Integration Points
These functions are called from `exstoren.c` after source resolution and optional type conversion. They are therefore the final storage layer for named or temporary string/buffer objects throughout AML execution.

## Risks
Ownership flags are the key hazard: both routines must avoid freeing or writing through static storage inherited from ACPI tables. Buffer copies intentionally preserve target length when the source is shorter, while string copies always update length to the exact source length; changing either policy would alter AML-visible behavior.

## Test/Build Signals
The only runtime signal beyond status codes is a debug print when a source buffer is truncated. Good coverage includes self-assignment, mutable versus static destinations, shorter source into larger target, longer source requiring truncation or reallocation, and zero-length targets.
