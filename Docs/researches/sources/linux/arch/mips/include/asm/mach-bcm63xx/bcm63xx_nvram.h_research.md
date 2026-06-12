# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_nvram.h

## Purpose
This header defines the BCM63xx NVRAM access API. It lets early board code initialize an internal NVRAM copy, retrieve the board name, allocate MAC addresses from the NVRAM pool, and query the PSI partition size.

## Important APIs/Data Structures
The key APIs are `bcm63xx_nvram_init()`, `bcm63xx_nvram_get_name()`, `bcm63xx_nvram_get_mac_address()`, and `bcm63xx_nvram_get_psi_size()`.

## Control Flow
Early platform code calls `bcm63xx_nvram_init()` with the raw NVRAM address, which copies and validates the contents. Later board and network setup code queries the board name, consumes MAC addresses one by one, and fetches PSI sizing information as needed.

## Dependencies
The header includes `linux/types.h` and depends on implementation code to parse and checksum the NVRAM format. It also couples indirectly to board setup and Ethernet registration code that consume the returned metadata.

## Integration Points
It integrates firmware-stored board identity and MAC provisioning with BCM63xx board detection and Ethernet device registration. It is likely used very early in `board_prom_init()` or related setup code.

## Risks
The API explicitly notes that the returned board name may not be null-terminated when exactly 16 bytes long, so callers must treat it carefully. MAC allocation is stateful by design, which means ordering and repeated calls matter.

## Test/Build Signals
Build validation is simple. Runtime signals are successful checksum validation, correct board naming, deterministic MAC allocation, and plausible PSI sizing derived from the stored NVRAM image.
