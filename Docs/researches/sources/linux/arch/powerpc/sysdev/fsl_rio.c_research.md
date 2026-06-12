# Research: sources/linux/arch/powerpc/sysdev/fsl_rio.c

## Purpose
Implements Freescale RapidIO controller setup for peer-to-peer networks, including local/remote configuration-space access, inbound window programming, message/doorbell/port-write manager hookup, and optional machine-check recovery for failed maintenance reads.

## Important APIs/Data Structures
Global state includes `rio_regs_win`, `rmu_regs_win`, `rio_law_start`, `dbell`, and `pw`. Exported API is `fsl_rio_mcheck_exception()` on e500. Key internals are `fsl_local_config_read/write()`, `fsl_rio_config_read/write()`, `fsl_map_inb_mem()`, `fsl_unmap_inb_mem()`, `fsl_rio_port_error_handler()`, `fsl_rio_setup()`, and the platform-driver probe. Per-port state lives in `struct rio_priv`.

## Control Flow
`fsl_of_rio_rpn_init()` registers the platform driver. Probe calls `fsl_rio_setup()`, which maps controller and RMU register windows, allocates shared `rio_ops`, resolves RMU/doorbell/port-write OF nodes, allocates global doorbell and port-write managers, and then walks child port nodes. For each port it allocates a `rio_mport` plus `rio_priv`, requests its I/O window resource, checks and possibly restarts port training, configures host/master bits, initializes ATMU pointers, enables “accept all ID,” maps the maintenance window, sets up RMU state, resets inbound windows, and registers the master port with the RapidIO core. Runtime config-space access serializes maintenance operations with `fsl_rio_config_lock`, programs the maintenance ATMU target, and performs aligned MMIO accesses guarded by exception-table fixups. Inbound memory mapping validates power-of-two size, alignment, conflict absence, and free window availability before programming RIW registers.

## Dependencies
Depends on OF address/IRQ parsing, generic RapidIO core APIs, RMU/doorbell/message-unit helpers declared in `fsl_rio.h`, exception-table support, and PowerPC MMIO/user-access helpers.

## Integration Points
Acts as the main Freescale RapidIO host-port backend and hands off messaging, doorbells, and port-write traffic to RMU companion code. It also integrates with e500 machine-check handling for maintenance transaction faults.

## Risks
Global singleton state (`dbell`, `pw`, mapped windows) assumes one controller stack and makes partial teardown/error recovery awkward. Maintenance transactions rely on aligned accesses and exception fixups; errors outside that model can machine-check the system. Port restart logic and inbound-window conflict checks are hardware-specific and easy to regress.

## Test/Build Signals
Built under `CONFIG_FSL_RIO`. Runtime success includes port discovery, successful training/restart, registered `rio_mport` instances, working maintenance reads/writes, and functional RMU-backed messaging/doorbells. Failure signals are missing OF nodes, port-not-ready logs, resource-request failures, or maintenance access machine checks that cannot be recovered.
