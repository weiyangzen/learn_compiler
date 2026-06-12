# Research: sources/linux/drivers/acpi/acpica/hwvalid.c

**Purpose**
This file validates AML-originated I/O port accesses against ACPICA policy before they reach the OSL, enforcing protected-port rules and providing compatibility fallbacks for partial-width accesses.

**Important APIs/Data Structures**
- `acpi_hw_validate_io_request(acpi_io_address address, u32 bit_width)`: core validator for one access.
- `acpi_hw_read_port(...)` and `acpi_hw_write_port(...)`: front-ends over `acpi_os_read_port` / `acpi_os_write_port`.
- `acpi_hw_validate_io_block(u64 address, u32 bit_width, u32 count)`: validates repeated registers in a block.
- `acpi_protected_ports[]`: ordered table of reserved I/O port ranges with `_OSI`-conditioned legality.
- Globals `acpi_gbl_osi_data` and `acpi_gbl_truncate_io_addresses`.

**Control Flow**
Validation first checks supported widths, computes byte length and last address, rejects ranges above 64K, then scans the protected-port table for any overlap. A range is illegal either unconditionally or when BIOS `_OSI` behavior matches the table entry. Read/write wrappers optionally truncate to 16 bits, attempt the full request, and if the only failure is `AE_AML_ILLEGAL_ADDRESS`, they retry byte-by-byte and ignore protected bytes to mimic other ACPI implementations.

**Dependencies**
Uses OSL port I/O functions, ACPICA debug/error reporting, and global OSI state set during device initialization. The validator is policy-only; actual hardware access is delegated outward.

**Integration Points**
This module sits between AML field/operation-region evaluation and raw port I/O. Its behavior is indirectly influenced by namespace-executed `_OSI` methods and by initialization code that flips `acpi_gbl_truncate_io_addresses` for Windows-compatible behavior.

**Risks**
Policy is intentionally compatibility-driven, so byte-granularity fallback can mask illegal multi-byte accesses instead of failing hard. Incorrect protected-port ordering or bad OSI state would change hardware visibility in subtle ways.

**Test/Build Signals**
The protected-port table and byte-fallback logic are the main regression surface. Useful tests include overlapping requests, 8/16/32-bit boundaries, >64K rejection, truncation mode, and conditional denial based on `_OSI` results.
