# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_hal.h

## Purpose
Declares low-level hardware abstraction constants and CSR accessor macros for QAT accelerator-engine control, firmware control unit operations, SRAM writes, and capability-register access during firmware loading and bring-up.

## Important APIs/data structures
Defines global CSR enums like `MISC_CONTROL`, `ICP_RESET`, and `ICP_GLOBAL_CLK_ENABLE`; AE CSR enums such as `USTORE_ADDRESS`, `CTX_ENABLES`, and `AE_MISC_CONTROL`; FCU register and command/status enums; and accessor macros including `SET_CAP_CSR()`, `GET_CAP_CSR()`, `AE_CSR_ADDR()`, `SET_AE_CSR()`, `GET_AE_CSR()`, `AE_XFER_ADDR()`, `SET_AE_XFER()`, and `SRAM_WRITE()`.

## Control flow
The file itself is declarative, but it underpins firmware-loader control flow: caller code computes MMIO addresses from a loader handle, writes reset/clock/FCU CSRs, updates AE local and transfer registers, and copies microcode into SRAM.

## Dependencies
Depends on `icp_qat_fw_loader_handle.h`, which supplies the aggregate loader/MMIO handle passed into these macros.

## Integration points
Used by firmware loading, authentication, and low-level chip bring-up code, not by the higher algorithm transport path directly. It complements `icp_qat_uclo.h` and `icp_qat_fw_loader_handle.h`.

## Risks
These macros perform raw MMIO writes with almost no type safety. A wrong CSR constant or a stale handle mapping can directly wedge hardware or break firmware authentication flow. The file also mixes legacy and newer 4xxx-style offsets, so chip selection must be exact.

## Test/build signals
Build signals are limited to macro expansion in loader code. Runtime signals include successful resets, FCU command completion, and correct AE/SRAM programming during firmware bring-up.
