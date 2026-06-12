# Research: sources/linux/drivers/nvmem/sec-qfprom.c

## Purpose
Exposes secure Qualcomm QFPROM corrected fuse space through SCM-mediated reads.

## Important APIs/data structures
`struct sec_qfprom` stores the physical base and device. `sec_qfprom_reg_read()` caches one 32-bit SCM read and serves individual bytes from it.

## Control flow
Probe reads the memory resource start/size without ioremapping, fills byte-stride NVMEM config, and registers. Reads walk byte-by-byte, issuing `qcom_scm_io_readl()` whenever the target crosses a 32-bit boundary.

## Dependencies
Depends on Qualcomm SCM firmware API, platform resources, NVMEM provider core, and OF matching.

## Integration points
Matches `qcom,sec-qfprom`; this is for secure-access systems where normal MMIO QFPROM reads are not allowed.

## Risks
Every aligned word read depends on firmware access policy. The provider is not explicitly marked read-only in config despite only providing `reg_read`; write support is absent. Firmware failures map to `-EINVAL`.

## Test/build signals
Runtime error `Couldn't access fuse register` indicates SCM denial or failure. Probe fails if the resource is missing or NVMEM registration fails.
