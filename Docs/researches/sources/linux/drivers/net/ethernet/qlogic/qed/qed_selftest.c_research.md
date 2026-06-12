# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_selftest.c

## Purpose
`qed_selftest.c` implements QED diagnostic self-tests for memory, interrupts, registers, clocks, and NVRAM image CRCs.

## Important APIs/Data Structures
- `qed_selftest_memory()` and `qed_selftest_interrupt()` both run `qed_sp_heartbeat_ramrod()` for each hardware function.
- `qed_selftest_register()` runs the MCP register BIST per hardware function with a PTT.
- `qed_selftest_clock()` runs the MCP clock BIST per hardware function with a PTT.
- `qed_selftest_nvram()` reads all MCP-reported NVRAM images except MDUMP images and validates stored CRCs.
- `struct bist_nvm_image_att` supplies image type, start address, and length for NVRAM validation.

## Control Flow
Memory and interrupt tests iterate over all HWFNs and return the first heartbeat failure. Register and clock tests acquire a PTT per HWFN, call the corresponding MCP BIST, release the PTT, and stop on failure. The NVRAM test acquires a PTT on the leading HWFN, gets the image count, iterates image attributes, skips MDUMP, allocates a buffer, reads each image, converts all non-CRC words to big-endian order, computes CRC32 over the payload, compares it to the trailing stored CRC, and releases resources on success or failure.

## Dependencies
The file depends on Linux `crc32`, QED SP heartbeat ramrods, MCP BIST/NVM APIs, PTT acquisition/release, device/HWFN iteration helpers, and NVM type definitions.

## Integration Points
The exported functions are declared in `qed_selftest.h` and can be used by device diagnostic or ethtool self-test paths. They rely on MCP firmware to execute BIST tests and expose NVRAM image metadata.

## Risks
The memory and interrupt tests are currently identical heartbeat checks, so they may not distinguish actual memory versus interrupt failures. NVRAM validation assumes image length is at least four bytes and word-aligned for the conversion loop. The CRC path mutates the read buffer in place before comparison and skips MDUMP because crash dump collection invalidates its CRC.

## Test/Build Signals
Build requires MCP BIST APIs and CRC32 support. Runtime signals include successful heartbeat on every HWFN, successful PTT acquisition, MCP BIST return codes, NVRAM image reads, and matching calculated versus stored CRC for every non-MDUMP image.
