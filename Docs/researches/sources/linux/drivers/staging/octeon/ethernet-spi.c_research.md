# Research: sources/linux/drivers/staging/octeon/ethernet-spi.c

## Purpose
Adds SPI4 interface support for Octeon Ethernet, including SPI error interrupt handling, retraining, and periodic SPI4000 speed checks.

## Important APIs/Data Structures
`number_spi_ports` tracks shared IRQ users, and `need_retrain[2]` marks interfaces needing restart. Public functions are `cvm_oct_spi_init()` and `cvm_oct_spi_uninit()`.

## Control Flow
First SPI port initialization requests the shared RML IRQ, increments the port count, enables SPX/STX error masks for interface-leading ports, assigns polling, and runs common netdev init. The RML IRQ checks NPI interrupt blocks, reports/clears SPX and STX errors, disables masks, and marks the interface for retrain. The poller restarts interfaces flagged for retrain and checks one SPI4000 port per second. Uninit disables masks and frees the IRQ when the last SPI port leaves.

## Dependencies
Depends on Octeon SPI/SPX/STX/NPI CSRs, IRQ handling, common netdev init/uninit, and helper functions such as `cvmx_spi_restart_interface()` and `cvmx_spi4000_check_speed()`.

## Integration Points
Selected by `ethernet.c` for `CVMX_HELPER_INTERFACE_MODE_SPI` netdevs named `spi%d`.

## Risks
Shared global counters and retrain flags assume limited interface instances. Error masks are disabled on any SPI error until polling retrains the interface. Slow SPI4000 checks intentionally delay speed-change detection.

## Test/Build Signals
SPI ports should request one shared RML IRQ, log SPX/STX errors, retrain after errors, and release the IRQ only after all SPI ports are uninitialized.
