# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_common_drv.h

## Purpose
This header is the public interface of the common driver core. It declares device status bits, service registration, lifecycle APIs, reset/AER helpers, transport and IRQ hooks, PF/VF helpers, algorithm registration entry points, and HAL/UOF loader functions.

## Important APIs/Data Structures
Important data is the `ADF_STATUS_*` bit set and `service_hndl`. Important APIs include `adf_dev_up()`, `adf_dev_down()`, `adf_dev_restart()`, the device-manager helpers, AER/reset helpers, SR-IOV helpers, and the HAL/UOF loader declarations.

## Control Flow
There is no runtime flow in the header, but it defines the major control-flow edges used by probe, remove, AER, service registration, and firmware-loading code throughout the tree.

## Dependencies
It depends on `adf_accel_devices.h` and the HAL/UOF loader headers, and it is consumed by almost every listed source file.

## Integration Points
It is the main API seam between family-specific probe/hw-data code and the large shared runtime implemented in the common module.

## Risks
The main risk is broad semantic coupling. A change in one status bit or lifecycle helper signature can affect reset, startup, VF handling, and userspace control at the same time.

## Test/Build Signals
Signals are broad compile coverage and correct symbol resolution across the common and family modules. There are no tests in the header.
