# Research: sources/linux/arch/powerpc/platforms/chrp/nvram.c

## Purpose
Implements CHRP `/dev/nvram` backend hooks using RTAS NVRAM fetch/store services. It exposes bytewise read/write callbacks and reports the firmware-advertised NVRAM size.

## Important APIs/Data Structures
Defines `chrp_nvram_read_val()`, `chrp_nvram_write_val()`, `chrp_nvram_size()`, and `chrp_nvram_init()`. The core state is `nvram_size`, a 4-byte staging buffer, and `nvram_lock`, which serializes RTAS access.

## Control Flow
Initialization locates the `nvram` OF node, reads its `#bytes` property, records the size, and installs function pointers into `ppc_md`. Each read/write validates bounds, acquires the spinlock, issues `rtas_call()` for one byte, and falls back to logging or `0xff` on firmware failure.

## Dependencies
Relies on Open Firmware node discovery, RTAS service tokens `RTAS_FN_NVRAM_FETCH` and `RTAS_FN_NVRAM_STORE`, and the architecture machine descriptor `ppc_md`. It also uses `__pa()` to hand the RTAS layer a physical address for the temporary buffer.

## Integration Points
Wires CHRP NVRAM into the generic PowerPC machine descriptor so higher-level NVRAM and RTC consumers can use standard hooks. It is activated from `chrp_init2()` in `setup.c` when NVRAM support is enabled.

## Risks
The implementation is intentionally byte-at-a-time, so firmware latency can be high and partial RTAS failures map to weak error reporting. The static 4-byte buffer and physical-address handoff are safe only because calls are serialized and request exactly one byte.

## Test/Build Signals
Build signal is successful linkage when RTAS and OF support are present. Runtime signal is the boot log line reporting NVRAM capacity plus correct behavior of higher-level NVRAM consumers and error logs on out-of-range or failed RTAS operations.
