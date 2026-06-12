# Research: sources/linux/drivers/s390/char/diag_ftp.h

## Purpose
`diag_ftp.h` declares the z/VM DIAG X'2C4' HMC FTP backend interface used by the generic HMC drive FTP layer.

## Important APIs/Data Structures
The header declares `diag_ftp_startup()`, `diag_ftp_shutdown()`, and `diag_ftp_cmd(const struct hmcdrv_ftp_cmdspec *ftp, size_t *fsize)`. It includes `hmcdrv_ftp.h` for the command specification type and documents that exported functions are not reentrant.

## Control Flow
The header has no runtime flow. Its contract supports backend startup, one serialized transfer at a time, and backend shutdown.

## Dependencies
It depends on the generic HMC FTP command structure and ssize_t/size_t definitions included through kernel headers pulled by that interface. Implementation requires z/VM diagnose support, but consumers only see this narrow backend API.

## Integration Points
`hmcdrv_ftp.c` references these declarations when building the z/VM operation table. `diag_ftp.c` provides the definitions.

## Risks
The non-reentrancy warning is part of the API contract. Calling `diag_ftp_cmd()` without serialization or before startup can race global interrupt/completion state. Signature changes would affect backend selection in the generic FTP layer.

## Test/Build Signals
Build validation ensures the HMC FTP composite object links with `diag_ftp.c`. Runtime validation belongs to `hmcdrv_ftp_startup()` and transfer tests on z/VM.
