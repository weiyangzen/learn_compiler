# Research: sources/linux/arch/mips/lantiq/xway/vmmc.c

## Purpose
- Reserves a 1 MiB coherent DMA buffer for the XWAY VMMC/CP1 use case and exposes its physical base address to other kernel code.

## Important APIs/Data Structures
- `ltq_get_cp1_base()` returns the reserved base address and panics if probe has not initialized it.
- `vmmc_probe()` allocates the coherent memory, walks optional GPIOs, and tags them as `vmmc-relay` outputs.
- The file is registered through `builtin_platform_driver(vmmc_driver)` with OF compatible `lantiq,vmmc-xway`.

## Control Flow
- During builtin driver probe, the code allocates a 1 MiB coherent block, converts the DMA handle to a CPU physical address with `CPHYSADDR`, stores it in `cp1_base`, and then requests each GPIO line as an initially-high output.
- Probe finishes by logging the reserved memory size and address.

## Dependencies
- Depends on generic platform, GPIO descriptor, and DMA-mapping APIs plus a matching device-tree node.
- Assumes some other code path will later call `ltq_get_cp1_base()` and interpret the returned address correctly.

## Integration Points
- This is a bring-up helper for telephony/VMMC-style firmware or DSP consumers that need a reserved CP1 memory region and associated relay GPIOs.

## Risks
- The code never checks whether `dma_alloc_coherent()` failed before converting the returned address, so a failed allocation could propagate a bogus `cp1_base` value.
- The exported getter panics if called too early, which couples consumer probe order tightly to this builtin driver.

## Test/Build Signals
- The main runtime signal is the `reserved 1MB at ...` log line.
- Functional validation depends on downstream consumers successfully using the reserved memory and relay GPIOs.
