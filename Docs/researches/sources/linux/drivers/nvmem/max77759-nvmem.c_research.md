# Research: sources/linux/drivers/nvmem/max77759-nvmem.c

## Purpose
Exposes MAX77759 user-space NVMEM behind the MAXQ command interface as a byte-addressable EEPROM-style NVMEM provider.

## Important APIs/data structures
`struct max77759_nvmem` keeps the child device and parent `struct max77759`. Read/write callbacks build `max77759_maxq_command` and validate echoed response headers or full write payloads.

## Control flow
Probe gets parent driver data, builds a local `nvmem_config`, and registers byte-stride read/write operations. Reads send opcode, offset, and length, verify the response header, then copy payload bytes. Writes append the payload to the command and require the complete response to echo it.

## Dependencies
Depends on the MAX77759 MFD interface, platform driver matching, NVMEM provider core, overflow-safe flexible object helpers, and string/memory comparison helpers.

## Integration points
Instantiated as a child platform device or DT node compatible with `maxim,max77759-nvmem`; consumers see a small EEPROM typed NVMEM region.

## Risks
Protocol echo mismatches return `-EIO`. Offset and byte count are encoded into single command bytes, so the effective size is capped by MAXQ opcode length minus the 3-byte header. `ignore_wp` means NVMEM write-protect policy is bypassed for this provider.

## Test/build signals
Build requires MAX77759 MFD definitions. Runtime warnings `protocol error (read/write)` are the main failure signal.
