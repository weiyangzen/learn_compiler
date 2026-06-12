# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_vf_lib.c

## Purpose
`wx_vf_lib.c` contains VF-side ring, RSS, interrupt-vector, and address-list programming helpers. It converts generic `struct wx` queue/ring state into VF hardware register programming.

## important APIs/data structures
Exported functions are `wx_write_eitr_vf()`, `wx_configure_msix_vf()`, `wx_write_uc_addr_list_vf()`, `wx_configure_tx_vf()`, `wx_setup_psrtype_vf()`, `wx_setup_vfmrqc_vf()`, and `wx_configure_rx_ring_vf()`. It uses `struct wx_q_vector`, `struct wx_ring`, descriptor ring DMA addresses, RSS key/indirection tables, and VF register macros from `wx_vf.h`.

## control flow
Open/configuration paths call `wx_configure_msix_vf()` to map queue and misc causes to MSI-X vectors and write EITR values. Tx configuration iterates all Tx rings, disables each queue, programs descriptor base/head/tail/head-writeback registers, enables relaxed ordering, and polls for enable. Rx configuration sets packet split/RSS type, programs RSS key and RETA, configures each Rx ring, enables the queue, and allocates buffers.

## Dependencies
This file depends on `wx_type.h`, `wx_hw.h`, `wx_lib.h`, `wx_vf.h`, and `wx_vf_lib.h`. It calls shared helpers such as `wx_disable_rx_queue()`, `wx_enable_rx_queue()`, `wx_alloc_rx_buffers()`, `wx_desc_unused()`, and `wx_set_uc_addr_vf()`.

## integration points
`wx_vf_common.c` calls these helpers during `wx_configure_vf()` and MSI-X setup. VF netdevice Rx mode changes call `wx_write_uc_addr_list_vf()` to synchronize unicast filters with the PF via mailbox.

## Risks
Ring programming is order-sensitive: descriptor memory, head/tail pointers, and software indexes must be reset before enabling queues. `wx_setup_vfmrqc_vf()` assumes `rss_key` is allocated and `num_rx_queues` is nonzero. Hardware polling only logs Tx enable timeouts; callers do not receive a hard failure from `wx_configure_tx_vf()`.

## test/build signals
Runtime validation includes successful VF Tx/Rx after open, nonzero interrupt delivery, RSS indirection programming, unicast list updates, and absence of queue enable timeout logs. Build validation is through VF driver linkage.
