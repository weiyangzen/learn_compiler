# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/tp.c

## Purpose

`tp.c` implements the T1/T2 Transport Processor module wrapper for the `cxgb` driver. It allocates the TP software object, initializes TP hardware registers, controls TP interrupt masking/clearing, toggles checksum offload bits, and resets the TP during adapter hardware initialization.

## Important APIs/data structures

`struct petp` is the private TP handle and only stores the owning `adapter_t *`. Public functions include `t1_tp_create`, `t1_tp_destroy`, `t1_tp_intr_enable`, `t1_tp_intr_disable`, `t1_tp_intr_clear`, `t1_tp_intr_handler`, `t1_tp_set_ip_checksum_offload`, `t1_tp_set_tcp_checksum_offload`, and `t1_tp_reset`.

`tp_init` programs input/output TP configuration, global defaults such as TTL and SYN-cookie parameter, PM/offload mode, checksum verification/generation, 5-tuple mode, and T2 multi-port pause deadlock avoidance through `A_TP_TX_DROP_CONFIG`.

## Control flow

Creation allocates a zeroed `petp` and stores the adapter pointer. Reset calls `tp_init` and then writes `F_TP_RESET` to `A_TP_RESET`. Interrupt enable reads `A_PL_ENABLE`, then either enables FPGA TP interrupts under `CONFIG_CHELSIO_T1_1G` for non-ASIC adapters or masks all ASIC TP internal interrupts and enables the PL TP bit. Disable and clear mirror that split. The ASIC interrupt handler reads and clears `A_TP_INT_CAUSE`; FPGA handling returns a simple handled value because FPGA TP interrupts are not supported in the same way.

Checksum offload setters read `A_TP_GLOBAL_CONFIG`, set or clear `F_IP_CSUM` or `F_TCP_CSUM`, and write the value back.

## Dependencies

The file includes `common.h`, `regs.h`, `tp.h`, and optionally `fpga_defs.h`. It depends on adapter register access through `readl/writel`, adapter capability helpers such as `t1_is_asic` and `is_T2`, TP parameter fields from `struct tp_params`, and Linux memory allocation/freeing.

## Integration points

`subr.c` creates and destroys TP state and invokes `t1_tp_reset` during `t1_init_hw_modules`. Adapter interrupt management calls TP interrupt enable/disable/clear/handler APIs. Offload feature configuration can use the checksum toggles to control TP behavior.

## Risks

`t1_tp_create` ignores the `tp_params *p` argument except for API symmetry, so all hardware setup is deferred to reset. `tp_init` returns early on non-ASIC adapters, leaving FPGA behavior dependent on other paths. ASIC TP interrupts are explicitly not used, so unexpected TP causes may be cleared without detailed accounting. Register field correctness is critical because TP input/output configuration controls checksum validation, Ethernet/CPL routing, and offload disablement.

## Test/build signals

Build signals include compiling both ASIC-only and `CONFIG_CHELSIO_T1_1G` paths. Runtime validation includes successful adapter probe, no TP interrupt storms, correct PL interrupt enable bits, checksum offload behavior matching feature toggles, offload-disabled behavior when PM size is zero, and stable multi-port T2 operation under pause-frame pressure.
