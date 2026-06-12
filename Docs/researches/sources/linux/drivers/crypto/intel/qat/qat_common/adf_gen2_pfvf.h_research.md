# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen2_pfvf.h

## Purpose
This header defines generation-2 PF/VF interrupt-source register offsets and exposes the PF/VF ops initializers, with disabled stubs when SR-IOV support is not compiled in.

## Important APIs/Data Structures
- Register-offset macros: `ADF_GEN2_ERRSOU3`, `ADF_GEN2_ERRSOU5`, `ADF_GEN2_ERRMSK3`, `ADF_GEN2_ERRMSK5`.
- Under `CONFIG_PCI_IOV`: `adf_gen2_init_pf_pfvf_ops()` and `adf_gen2_init_vf_pfvf_ops()`.
- Without `CONFIG_PCI_IOV`: inline stubs that set `pfvf_ops->enable_comms = adf_pfvf_comms_disabled`.

## Control Flow
The only logic is in the fallback inline stubs, which explicitly disable mailbox communication when SR-IOV support is not present.

## Dependencies
It includes `adf_accel_devices.h` and `adf_common_drv.h` for the PF/VF ops structure and the disabled-comms helper.

## Integration Points
This header is the build-time switch point between full PF/VF communication support and a harmless disabled stub. It pairs directly with the gen2 implementation file.

## Risks
Callers must tolerate that, in non-IOV builds, the ops table only advertises disabled communication. Any code assuming send/receive hooks are populated without checking configuration would misbehave.

## Test/Build Signals
The `#if defined(CONFIG_PCI_IOV)` split is the main build signal. Correct build behavior is either full linkage to `adf_gen2_pfvf.c` or compilation of the inline disabled stubs.
