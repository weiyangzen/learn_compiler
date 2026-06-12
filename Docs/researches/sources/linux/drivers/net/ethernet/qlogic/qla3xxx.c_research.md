# Research: sources/linux/drivers/net/ethernet/qlogic/qla3xxx.c

## Purpose

`qla3xxx.c` is a complete Linux Ethernet driver for QLogic ISP3XXX/QLA3022/QLA3032 NIC HBAs. It handles PCI probe/remove, register access, NVRAM reads, PHY/PETBI setup, link-state management, netdev/ethtool operations, DMA queue allocation, RX/TX descriptor processing, NAPI polling, interrupt handling, MSI option support, reset recovery, and timeout recovery in one monolithic source file.

## Important APIs and Data Structures

- Module/PCI APIs: `ql3xxx_probe()`, `ql3xxx_remove()`, `ql3xxx_driver`, `ql3xxx_pci_tbl`, and `module_pci_driver()`.
- Netdev APIs: `ql3xxx_open()`, `ql3xxx_close()`, `ql3xxx_send()`, `ql3xxx_set_mac_address()`, `ql3xxx_tx_timeout()`, and `ql3xxx_netdev_ops`.
- Ettool APIs: `ql_get_drvinfo()`, `ql_get_msglevel()`, `ql_set_msglevel()`, `ql_get_pauseparam()`, `ql_get_link_ksettings()`, and `ql3xxx_ethtool_ops`.
- Interrupt/NAPI APIs: `ql3xxx_isr()`, `ql_poll()`, `ql_tx_rx_clean()`, `ql_process_mac_tx_intr()`, `ql_process_mac_rx_intr()`, and `ql_process_macip_rx_intr()`.
- Hardware setup APIs: register access helpers, semaphore helpers, EEPROM helpers, `ql_get_nvram_params()`, MII/PHY/PETBI helpers, `PHY_Setup()`, `ql_adapter_initialize()`, `ql_adapter_reset()`, `ql_adapter_up()`, and `ql_adapter_down()`.
- Work/timer APIs: `ql3xxx_timer()`, `ql_link_state_machine_work()`, `ql_reset_work()`, `ql_tx_timeout_work()`, and `ql_cycle_adapter()`.
- Important data structures include `struct ql3_adapter`, `struct ql3xxx_port_registers`, `struct ql3xxx_host_memory_registers`, `struct ql3xxx_local_ram_registers`, `struct ql_rcv_buf_cb`, `struct ql_tx_buf_cb`, `struct ob_mac_iocb_req`, `struct ob_mac_iocb_rsp`, `struct ib_mac_iocb_rsp`, `struct ib_ip_iocb_rsp`, `struct net_rsp_iocb`, `struct oal`, `struct oal_entry`, and `struct PHY_DEVICE_INFO`.

## Control Flow

PCI probe enables the device, requests BAR regions, sets bus master and 64-bit DMA, allocates an Ethernet netdev with private `struct ql3_adapter`, maps device registers from BAR 1, initializes locks, installs netdev and ethtool ops, adds NAPI, reads and validates NVRAM, derives MAC/function/PHY information, sets MTU and MAC address from NVRAM, records board information, optionally adjusts PCI-X read byte count for jumbo frames, registers the netdev, creates a single-threaded workqueue, initializes delayed reset/timeout/link work, sets up the link timer, and logs adapter details.

Opening the interface calls `ql_adapter_up()`. It allocates all memory resources, optionally enables MSI, requests the IRQ, acquires the hardware driver semaphore, initializes the adapter registers and queues with `ql_adapter_initialize()`, releases the semaphore, marks the adapter up, starts the link-state timer, enables NAPI, and enables interrupts. Closing waits for adapter-up state, then `ql_adapter_down()` stops queue/carrier, clears flags, disables interrupts, frees IRQ/MSI, deletes the timer, disables NAPI, optionally resets the adapter while holding the driver semaphore, and frees all memory resources.

Memory allocation is staged by `ql_alloc_mem_resources()`: it derives large-buffer sizing from MTU, allocates a page for shadow producer/consumer indexes, allocates coherent request/response queues, allocates large and small buffer queues, allocates coherent small-buffer backing memory, allocates SKB-backed large receive buffers, initializes the large buffer queue, creates TX control blocks and outbound address lists, and points `rsp_current` at the response ring. Freeing unwinds these resources in reverse.

TX begins in `ql3xxx_send()`. It checks available request slots through `tx_count`, calculates required segments using `ql_get_seg_count()`, fills an outbound MAC IOCB, optionally enables QL3032 checksum offload, maps the SKB head/frags and continuation OALs through `ql_send_map()`, advances the request producer index with barriers, writes the producer register, and decrements `tx_count`. TX completions are handled by `ql_process_mac_tx_intr()`, which validates response flags, unmaps DMA segments, updates stats, frees the SKB, and increments `tx_count`.

RX completions are handled in NAPI. `ql_poll()` calls `ql_tx_rx_clean()`, which walks the response ring until the hardware producer shadow equals the software consumer or budget is reached. MAC and IP RX opcodes are dispatched to `ql_process_mac_rx_intr()` and `ql_process_macip_rx_intr()`. The driver consumes small and large buffer slots, unmaps the received SKB buffer, handles QL3022 two-buffer header reconstruction or QL3032 checksum flags, sets protocol/checksum state, submits the SKB via `napi_gro_receive()`, updates stats, and releases buffer controls back to the free list. When the budget is not exhausted, NAPI completion updates small/large buffer queue producer registers and the response consumer index, then reenables interrupts.

Interrupt handling in `ql3xxx_isr()` reads `ispControlStatus`. Fatal errors or reset requests stop the queue, mark link down, disable interrupts, set reset flags, and queue reset work. Completion interrupts disable interrupts and schedule NAPI. Other interrupts return `IRQ_NONE`.

Link management uses a timer that queues `ql_link_state_machine_work()`. The work function reads link state under `hw_lock`, skips work during reset, starts PHY/PETBI negotiation when needed, finishes autonegotiation, configures MAC speed/duplex/pause, starts/stops netdev queue and carrier, clears link-down detect bits, and rearms the timer.

Reset and timeout recovery use workqueue callbacks. TX timeout queues `ql_tx_timeout_work()`, which cycles the adapter with reset. Hardware reset work frees outstanding TX SKBs and DMA mappings, clears reset interrupt bits, waits for soft reset completion, and either cycles the adapter without another reset or performs a full reset cycle on timeout.

## Dependencies

- Linux PCI, DMA, netdevice, ethtool, NAPI, SKB, VLAN, IP, interrupt, timer, workqueue, spinlock, and MSI APIs.
- Hardware definitions and private structures from `qla3xxx.h`, including register layouts, descriptor formats, opcodes, bit masks, NVRAM layout, queue constants, and flag definitions.
- EEPROM, MII/PHY, PETBI, and MAC register protocols are implemented directly through memory-mapped register access and hardware semaphores.
- Optional behavior depends on the `msi` and `debug` module parameters and on device IDs `QL3022_DEVICE_ID` versus `QL3032_DEVICE_ID`.

## Integration Points

- The Linux networking stack enters through `net_device_ops`, NAPI, ethtool ops, `register_netdev()`, queue/carrier APIs, and SKB transmit/receive paths.
- PCI core integration happens through `ql3xxx_driver` and the QLogic PCI IDs.
- Hardware integration is direct: BAR-mapped registers, coherent DMA rings, shadow index memory, firmware IOCBs, NVRAM words, PHY/PETBI MII operations, and hardware semaphore registers.
- Workqueue/timer integration drives link polling and recovery outside interrupt context.

## Risks

- The file is highly stateful and lock-sensitive. Register page selection, hardware semaphores, and `hw_lock` assumptions are embedded in many helper comments; moving calls without preserving lock context can corrupt hardware access.
- DMA mapping/unmapping in `ql_send_map()` and completion/reset paths is complex, especially for QL3032 OAL continuation entries. A notable risk area is error unwind correctness after partial mapping.
- RX buffer queue refill relies on release counts, free-list SKB allocation, and producer index batching. Allocation failures defer refill and can starve hardware if not recovered.
- QL3022 and QL3032 have different RX/TX formats and checksum capabilities; shared code must preserve device-specific branches.
- Reset paths run concurrently with interrupts, timers, NAPI, and close/remove flows. Incorrect flag or work cancellation handling can race with freed resources.
- NVRAM checksum and PHY detection failures abort probe or initialization; unsupported PHYs are fatal.
- `ql3xxx_remove()` cancels delayed works but does not visibly synchronize all paths before workqueue destruction in the same way newer drivers often do, so teardown ordering should be treated carefully when modifying recovery code.

## Test and Build Signals

- Build coverage requires `qla3xxx.h` and kernel networking/PCI/DMA APIs. Both QL3022 and QL3032 code paths should compile, including checksum/SG support for QL3032.
- Probe signals include successful NVRAM checksum, register mapping, netdev registration, workqueue creation, MAC/MTU setup from NVRAM, and board info logs.
- Open/load signals include memory allocation success, IRQ/MSI setup, driver semaphore acquisition, adapter initialization completion, NAPI enable, interrupts enabled, and link timer activity.
- Traffic signals include TX completions increasing `tx_count`, RX completions delivered via GRO, checksum-unnecessary marking on valid QL3032 IP completions, and queue producer/consumer indexes advancing.
- Failure tests should cover NVRAM checksum failure, DMA allocation/mapping failures, IRQ request failure, TX timeout recovery, fatal interrupt reset, soft reset requested by another function, link flap/autonegotiation, close/remove during pending work, and MTU selection between normal and jumbo modes.
