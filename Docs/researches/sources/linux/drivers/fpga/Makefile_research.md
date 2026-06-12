# Research: sources/linux/drivers/fpga/Makefile

## Purpose
- Maps FPGA Kconfig symbols to kbuild objects for FPGA manager, bridge, region, DFL, secure update, PCI, and KUnit test drivers.
- Defines composite objects for the DFL FME and AFU drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_...) += ...` lines are the core build contract.
- `dfl-fme-objs` aggregates `dfl-fme-main.o`, `dfl-fme-pr.o`, `dfl-fme-error.o`, and `dfl-fme-perf.o`.
- `dfl-afu-objs` aggregates `dfl-afu-main.o`, `dfl-afu-region.o`, `dfl-afu-dma-region.o`, and `dfl-afu-error.o`.

## Control Flow
- During kbuild evaluation, enabled Kconfig symbols add their corresponding objects to the build.
- Composite object lists are linked into `dfl-fme.o` and `dfl-afu.o`, exposing internal cross-file symbols inside one module or built-in unit.
- No runtime logic lives here; failures appear at compile or link time.

## Dependencies
- Depends on the symbol definitions in `drivers/fpga/Kconfig`.
- Assumes source filenames and exported/internal symbols remain aligned with the listed object composition.

## Integration Points
- Connects Altera CvP/SPI/PR drivers, SoCFPGA bridge drivers, DFL FME/AFU drivers, Xilinx managers, Lattice/Microchip managers, and tests into the kernel build.
- The DFL composite lists are the integration point between main drivers and helper files such as error, perf, region, and DMA-region management.

## Risks
- Stale object names or missing helper objects can cause unresolved symbols or drivers that build without expected features.
- Composite-object changes can alter module boundaries and symbol visibility unexpectedly.

## Test/Build Signals
- Enabling each FPGA symbol should compile the named object or composite object.
- Link errors around `fme_*_ops`, `port_err_ops`, AFU region helpers, or FME PR helpers would point directly to this file or its composite lists.
