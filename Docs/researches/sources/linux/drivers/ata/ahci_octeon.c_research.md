# Research: sources/linux/drivers/ata/ahci_octeon.c

## Purpose
`ahci_octeon.c` is not a full AHCI host driver by itself; it is a Cavium Octeon III glue layer that configures a SATA UCTL shim and then instantiates the generic `ahci-platform` child device from device tree. Its job is to prepare endian and DMA-read-command settings before the generic driver takes over.

## Important APIs/Data Structures
- `ahci_octeon_probe()`: the only functional entry point.
- `CVMX_SATA_UCTL_SHIM_CFG`: shim register programmed for CSR endianness, DMA endianness, and DMA read command enable.
- `of_platform_populate()`: integration mechanism that creates the downstream AHCI platform core device.

## Control Flow
Probe maps resource 0, reads the shim configuration register, clears DMA and CSR endian fields, writes big-endian or little-endian mode depending on the kernel build, sets the DMA read command bit, and writes the result back. It then requires a device tree node and calls `of_platform_populate()` so the generic `ahci-platform` core beneath this wrapper can probe.

There is no custom suspend, resume, or data-path logic in this file. It is pure pre-probe glue plus child instantiation.

## Dependencies
- Octeon CSR access helpers `cvmx_readq_csr()` and `cvmx_writeq_csr()`.
- Platform MMIO mapping and device-tree child population.
- Indirect dependency on `ahci_platform.c`, because the populated child is what actually drives the SATA host.

## Integration Points
- This file hands off control to the generic platform AHCI driver instead of calling `ahci_platform_init_host()` itself.
- The DT hierarchy is the key integration point: the wrapper node must contain or reference a child compatible with the generic AHCI platform layer.

## Risks
- If shim endianness is misprogrammed, the downstream AHCI child will see a corrupted register view.
- The probe path assumes the device has an OF node; without one, it intentionally fails.
- Because it relies on child population, failures may appear as missing AHCI core probe rather than as direct wrapper errors.

## Test/Build Signals
- Registration signals are `module_platform_driver(ahci_octeon_driver)` and the `cavium,octeon-7130-sata-uctl` OF table.
- There are no PM hooks or tests in this file; the main runtime signal is successful child creation through `of_platform_populate()` after shim configuration.
