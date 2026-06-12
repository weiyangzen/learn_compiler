# Research: sources/linux/drivers/net/fddi/skfp/h/fplustm.h

## Purpose
This header defines FORMAC+ tag-mode data structures and constants used by the SKFP MAC and hardware module. It describes transmit/receive descriptors, queue control blocks, FIFO layout, FORMAC software state, multicast table storage, and receive-mode commands.

## Important APIs/Data Structures
`struct err_st` stores software-visible FORMAC error/statistic counters. `struct s_smt_fp_txd` and `struct s_smt_fp_rxd` model transmit and receive descriptors, including little-endian hardware fields, optional high DMA address words, virtual buffer pointers, next descriptor pointers, and OS-specific descriptor extensions. `union s_fp_descr` provides shared descriptor storage.

`struct s_smt_tx_queue` and `struct s_smt_rx_queue` track descriptor ring put/get pointers, free/used counts, and BMU register addresses. `struct s_smt_fifo_conf` stores RBC RAM and FIFO start/size boundaries. `struct s_smt_fp` is the main FORMAC software block embedded in `smc->hw`, carrying mode registers, receive mode state, error stats, special frame build buffer, TX/RX queues, FIFO config, cached status registers, register pointers, multicast CAM table, group/functional addresses, and slot usage counters.

Constants define special frame offsets, RBC memory size, synchronous traffic mode bits, FIFO sizes, queue indexes, multicast limits, and `mac_set_rx_mode()` commands.

## Control Flow
The header has no runtime flow, but its structures are initialized and mutated by `fplustm.c` and the OS-specific hardware module. Descriptor rings are filled by transmit/receive code, while `init_mac()` sets FIFO layout and BMU register pointers.

## Dependencies
The header assumes SKFP integer types, FDDI address types, OS-specific `struct s_txd_os` and `struct s_rxd_os` from `osdef1st.h`, and hardware pointer type `HW_PTR`. It also provides byte-reversal macros that can be overridden for AIX/Linux endian handling.

## Integration Points
`fplustm.c` owns most of `struct s_smt_fp` initialization and FORMAC programming. HWM macros in `hwmtm.h` inspect descriptor and queue fields. OS-specific TX/RX code uses descriptor OS extensions and queue pointers to map buffers and drive BMUs. ESS affects FIFO config through synchronous traffic mode fields.

## Risks
Descriptor field endianness and OS-specific extension size are hardware ABI details. FIFO boundaries must match the RBC memory map and descriptor queue counts. Multicast table limits reserve slots for SMT permanent addresses, so OS users must respect `FPMAX_MULTICAST - SMT_MAX_MULTI`. Optional 64-bit DMA fields depend on consistent `ENA_64BIT_SUP` configuration.

## Test/Build Signals
Build should validate descriptor structure sizes and OS extensions. Runtime tests should verify descriptor ring initialization, low/high DMA address handling on 64-bit hardware, FIFO split values under async-only and sync modes, multicast slot accounting, and receive-mode transitions.
