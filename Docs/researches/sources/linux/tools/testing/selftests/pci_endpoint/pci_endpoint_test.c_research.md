# Research: sources/linux/tools/testing/selftests/pci_endpoint/pci_endpoint_test.c

## Purpose
Validates the PCI endpoint test driver through `/dev/pci-endpoint-test.0`, covering BAR access, IRQ modes, data transfer, and doorbell behavior.

## Important APIs/Data Structures
Uses `pci_ep_ioctl(cmd, arg)` around `ioctl()`, `test_device`, `test_size[]`, `struct pci_endpoint_test_xfer_param`, and ioctl commands from `linux/pcitest.h` such as `PCITEST_BAR`, `PCITEST_BARS`, `PCITEST_SET_IRQTYPE`, `PCITEST_MSI`, `PCITEST_MSIX`, `PCITEST_READ`, `PCITEST_WRITE`, `PCITEST_COPY`, and `PCITEST_DOORBELL`.

## Control Flow
Fixtures open the endpoint device for each test and close it during teardown. BAR tests iterate BAR0 through BAR5 and skip disabled, reserved, or unsupported resources. Basic tests validate consecutive BARs and legacy/MSI/MSI-X IRQ paths. Transfer tests run read, write, and copy with memcpy and DMA variants over several sizes. The doorbell fixture checks optional doorbell support.

## Dependencies
Depends on the PCI endpoint test kernel driver, its character device, UAPI `pcitest.h`, interrupt support, optional DMA windows, and kselftest harness macros.

## Integration Points
Provides userspace coverage for the PCI endpoint subsystem and the matching endpoint-test kernel driver ioctls.

## Risks
Many failures reflect hardware or platform configuration rather than generic kernel logic. MSI-X loops can skip at the first disabled vector. DMA and inbound-window availability determine whether some cases pass or skip.

## Test/Build Signals
The kselftest harness reports per-fixture results. Skip reasons include disabled BARs, reserved BARs, unsupported subrange mapping, unavailable MSI/MSI-X vectors, insufficient inbound windows, and unsupported doorbell tests.
