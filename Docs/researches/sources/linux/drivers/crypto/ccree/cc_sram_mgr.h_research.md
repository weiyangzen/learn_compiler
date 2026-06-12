# Research: sources/linux/drivers/crypto/ccree/cc_sram_mgr.h

## Purpose
This header declares the CryptoCell SRAM manager interface and defines the size and sentinel constants that govern the software-managed SRAM pool.

## Important APIs/Data Structures
- `CC_CC_SRAM_SIZE`: default total SRAM capacity visible to the allocator when not defined elsewhere.
- `NULL_SRAM_ADDR`: failure sentinel returned by `cc_sram_alloc`.
- Public APIs:
  - `cc_sram_mgr_init`
  - `cc_sram_alloc`
  - `cc_set_sram_desc`
- Forward declaration of `struct cc_drvdata`.

## Control Flow
- Consumers initialize the SRAM manager once, allocate offsets as needed, and build copy descriptors for constant data to be written into SRAM.
- The header itself is declarative; execution lives in `cc_sram_mgr.c`.

## Dependencies
- Depends on `struct cc_hw_desc` being visible at inclusion sites because `cc_set_sram_desc` takes a descriptor array.
- Relies on `u32` typing from prior includes in consumers.

## Integration Points
- `cc_hash.c` uses all declared APIs in this subset.
- Other ccree engines can share the same allocator contract for on-chip constant tables or MLLI staging areas.

## Risks
- The default `CC_CC_SRAM_SIZE` can hide platform-specific overrides; if the real SRAM size differs and no override is provided, allocations will be misbounded.
- Consumers must interpret `NULL_SRAM_ADDR` correctly because it is a valid-looking `u32` value rather than a pointer.

## Test/Build Signals
- Build signal comes from successful prototype matching between this header and `cc_sram_mgr.c`.
- Runtime signal is indirect through SRAM consumers, especially hash constant initialization and resume-time reprogramming.
