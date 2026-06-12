# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_debugfs.c

## Purpose
`fm10k_debugfs.c` implements optional debugfs introspection for fm10k descriptor rings. It creates a driver root, per-interface directories, per-q_vector directories, and per-ring files that dump Tx or Rx descriptors through seq_file.

## Important APIs and Data Structures
- Driver lifecycle: `fm10k_dbg_init()` and `fm10k_dbg_exit()`.
- Interface lifecycle: `fm10k_dbg_intfc_init()` and `fm10k_dbg_intfc_exit()`.
- Queue-vector lifecycle: `fm10k_dbg_q_vector_init()` and `fm10k_dbg_q_vector_exit()`.
- Descriptor display uses `fm10k_dbg_desc_seq_start()`, `fm10k_dbg_desc_seq_next()`, `fm10k_dbg_tx_desc_seq_show()`, `fm10k_dbg_rx_desc_seq_show()`, and `fm10k_dbg_desc_open()`.
- Uses `struct dentry`, `struct seq_file`, `struct file_operations`, `struct fm10k_ring`, and `struct fm10k_q_vector`.

## Control Flow
Module/debugfs init creates the root directory named after `fm10k_driver_name`. Interface init creates a PCI-name directory under the root. q_vector init creates `q_vector.NNN`, then creates `tx_ring.NNN` and `rx_ring.NNN` files for each ring in the vector.

Opening a descriptor file selects Tx or Rx seq operations by comparing the ring pointer with `q_vector->rx.ring`, stores the ring in `seq_file->private`, and seq iteration walks descriptor indices from zero to `ring->count - 1`. Show functions print a header on index zero, then either report an unallocated ring or dump descriptor fields using `FM10K_TX_DESC()` / `FM10K_RX_DESC()`. Exit paths remove directories recursively and clear saved dentries.

## Dependencies
- Includes `fm10k.h`, `<linux/debugfs.h>`, and `<linux/seq_file.h>`.
- Built only when `CONFIG_DEBUG_FS` is enabled.
- Uses descriptor layouts from fm10k hardware headers and ring/q_vector fields from `fm10k.h`.

## Integration Points
- Driver module init/exit should call `fm10k_dbg_init()` / `fm10k_dbg_exit()`.
- PCI/netdev probe/remove paths call interface debugfs init/exit.
- Queue-vector allocation/free paths call q_vector debugfs init/exit.
- The header provides no-op stubs when debugfs is disabled, so callers can be unconditional.

## Risks
- Descriptor dumps read live ring memory without stopping queues; output is diagnostic and can race with hardware/driver updates.
- The Tx/Rx selection in open depends on ring memory layout within the q_vector allocation.
- Debugfs creation errors are not deeply handled; missing debugfs entries should not affect datapath behavior.
- Ring lifetime must outlive any open debugfs files or be protected by the driver teardown order.

## Test and Build Signals
- Build with `CONFIG_DEBUG_FS` enabled validates this file; disabled builds validate stubs.
- Runtime signals include `/sys/kernel/debug/<driver>/<pci>/q_vector.NNN/{tx,rx}_ring.NNN` entries, readable descriptor dumps, clean removal on interface teardown, and no crashes while queues are active.
