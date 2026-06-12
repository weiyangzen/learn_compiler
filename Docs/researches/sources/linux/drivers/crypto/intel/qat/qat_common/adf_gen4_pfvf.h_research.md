# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_pfvf.h

## Purpose
This header declares the generation-4 PF-side PF/VF ops initializer and provides a disabled stub when SR-IOV support is absent.

## Important APIs/Data Structures
- Under `CONFIG_PCI_IOV`: `void adf_gen4_init_pf_pfvf_ops(struct adf_pfvf_ops *pfvf_ops);`
- Without `CONFIG_PCI_IOV`: inline stub that assigns `adf_pfvf_comms_disabled` to `enable_comms`.

## Control Flow
The only executable logic is the non-IOV stub, which marks PF/VF communications disabled at ops-initialization time.

## Dependencies
It includes `adf_accel_devices.h` and `adf_common_drv.h` for the ops structure and disabled-comms helper.

## Integration Points
This file is the build-time interface between generic SR-IOV support and the gen4 PF mailbox implementation.

## Risks
Any caller assuming more PF/VF ops are always populated must account for the stubbed non-IOV build. The header intentionally exposes only PF-side initialization in this subset.

## Test/Build Signals
The `CONFIG_PCI_IOV` split is the main build signal. Successful build either links the real initializer or compiles the stub path.
