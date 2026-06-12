# Research: sources/linux/drivers/hwtracing/coresight/coresight-tpda.h

## Purpose
This header defines TPDA register offsets, bit fields, limits, driver state, and helper macros for sysfs attributes used by the TPDA CoreSight link driver.

## Important APIs/Data Structures
Important definitions include `TPDA_CR`, `TPDA_Pn_CR(n)`, `TPDA_FPID_CR`, `TPDA_SYNCR`, `TPDA_FLUSH_CR`, global control bits such as `TPDA_CR_ATID`, per-port element-size fields `TPDA_Pn_CR_CMBSIZE` and `TPDA_Pn_CR_DSBSIZE`, and `TPDA_MAX_INPORTS`. `struct tpda_drvdata` is the driver’s persistent state. `enum tpda_cr_mem`, `struct tpda_trig_sysfs_attribute`, and `tpda_trig_sysfs_rw()` support compact construction of typed sysfs attributes.

## Control Flow
The header itself has no executable control flow beyond the sysfs macro. The C driver uses these definitions to build register values before enabling a TPDA path, to program per-port control registers after upstream TPDM element-size discovery, and to store sysfs-requested settings until they are applied to hardware.

## Dependencies
The header assumes Linux bit helpers such as `BIT()` and `GENMASK()` are available through including C files. It depends conceptually on the CoreSight driver model because `struct tpda_drvdata` stores a `struct coresight_device *` and sysfs attributes operate on CoreSight parent devices.

## Integration Points
It is included by `coresight-tpda.c` and also indirectly relates to TPDM because TPDA ports encode DSB and CMB element sizes derived from TPDM properties. The sysfs macro binds attribute definitions to `tpda_trig_sysfs_show()` and `tpda_trig_sysfs_store()` implemented in the C file.

## Risks
Register field definitions must match hardware documentation; an incorrect mask or shift can mispacketize trace data for all downstream decoders. The `tpda_trig_sysfs_rw()` compound literal macro depends on static initialization behavior at file scope and on the matching show/store symbols being visible in the including C file.

## Test/Build Signals
Build signals include successful compilation of TPDA with all generated sysfs attributes. Runtime signals include correct ATID field programming, expected port enable bits, accurate DSB/CMB element-size fields, and sysfs toggles mapping to the intended `tpda_drvdata` booleans.
