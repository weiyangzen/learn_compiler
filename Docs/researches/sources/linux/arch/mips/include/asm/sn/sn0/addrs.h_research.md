# Research: sources/linux/arch/mips/include/asm/sn/sn0/addrs.h

## Purpose
This header provides the IP27/SN0-specific portion of the SGI SN address map: node size, NASID encoding, big-window and small-window layout, and the fixed physical addresses used by PROM and kernel low-memory infrastructure.

## Important APIs/Data Structures
The important API is a large macro set. It defines N-mode versus M-mode geometry (`NODE_SIZE_BITS`, `BWIN_SIZE_BITS`, NASID widths and masks), `NODE_SWIN_BASE`, big-window helpers like `NODE_BWIN_BASE` and `NODE_BWIN_ADDR`, aliases such as `CALIAS_BASE`, fixed addresses for PROM images and buffers (`IP27PROM_*`, `IO6PROM_*`, `SLAVESTACK_BASE`, `ENETBUFS_BASE`), and `KERN_NMI_ADDR` for locating per-slice NMI save areas.

## Control Flow
There is no runtime function body, but compile-time mode selection is crucial: `CONFIG_SGI_SN_N_MODE` and the default M-mode branch change node-size and window-size geometry, which in turn changes NASID placement and address decoding. Some macros are hidden from assembly or from non-PROM builds because they rely on C casts or describe PROM-only regions.

## Dependencies
The header expects generic address-space definitions from the parent SN address layer and is included from `asm/sn/addrs.h`. Many macros rely on identifiers such as `PHYS_TO_K0`, `PHYS_TO_K1`, `TO_NODE_UNCAC`, and `IP27_NMI_KREGS_OFFSET`, some of which are supplied by the more generic SN headers in this subset.

## Integration Points
SN0 boot code, PROM handoff, memory-map interpretation, and node-local resource access all integrate through this header. `hub.h`, `launch.h`, `nmi.h`, and `sn0/kldir.h` all rely on the address layout it defines.

## Risks
This is machine memory-map ABI. An incorrect mode assumption or wrong fixed address breaks PROM, low-memory data discovery, or widget-window access. The header also mixes transient PROM boot regions with permanent low-memory structures, which increases the risk of accidental overlap if constants are changed casually.

## Test/Build Signals
Build signal: successful preprocessing under both N-mode and M-mode configurations and correct assembly/C consumption by SN0 code. Runtime signals are correct node-window decoding, PROM image placement, and successful access to low-memory control structures and boot buffers.
