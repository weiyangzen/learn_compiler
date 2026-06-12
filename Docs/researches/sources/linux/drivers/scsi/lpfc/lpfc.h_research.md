# Research: sources/linux/drivers/scsi/lpfc/lpfc.h

## Purpose
Defines the central shared data model, constants, state flags, helper inlines, and hardware/software limits for the Emulex/Broadcom `lpfc` Fibre Channel driver.

## Important APIs/Data Structures
Major constants describe SLI revisions, target and scatter-gather limits, queue-depth tuning, heartbeat and error-attention timers, link speeds, VMID limits, congestion-management buffer formats, and feature masks. Core structures include `struct lpfc_dmabuf`, `struct lpfc_nvmet_ctxbuf`, `struct lpfc_dma_pool`, `struct hbq_dmabuf`, `struct rqb_dmabuf`, `lpfc_vpd_t`, `struct lpfc_stats`, `struct lpfc_vmid`, `struct lpfc_vmid_context`, `struct lpfc_vport`, `struct hbq_s`, `struct lpfc_mbox_ext_buf_ctx`, `struct lpfc_ras_fwlog`, `struct lpfc_hba`, and RX/congestion monitor structures. Important enums include discovery state, HBA state, HBA flags, FC flags, load flags, interrupt type, RAS state, IRQ channel mode, and mailbox/DMA helper types. Helper inlines include `lpfc_shost_from_vport`, `lpfc_set_loopback_flag`, `lpfc_is_link_up`, `lpfc_worker_wake_up`, `lpfc_readl`, `lpfc_sli_read_hs`, `lpfc_phba_elsring`, CPU selection helpers, EQ delay programming, VMID enable checks, and SLI2/3 versus SLI4 IOCB/WQE accessors.

## Control Flow
This header does not own one runtime flow, but it defines the state machines and storage used by the driver. Vport discovery states progress from unknown/link configuration through fabric login, nameserver registration/query, discovery list processing, authentication, and ready. HBA states progress from initialization and link-down/up through ready or error. Worker event bits signal timers, mailbox timeouts, heartbeat, fabric blocking, queue ramping, transmit servicing, and VMID checks to the driver worker thread. Inline helpers wake that worker, identify link-up states, read hardware status with unplug detection, clear error attention, choose the ELS ring depending on SLI revision, and normalize completion field access between older IOCB and SLI4 WQE/WCQE formats.

## Dependencies
Depends on SCSI host definitions, Linux hashtable, ktime, workqueues, debugfs configuration, PCI/MMIO concepts, DMA pools, mempools, timers, hrtimers, atomics, cpumasks, Fibre Channel and SLI hardware structures declared in other lpfc headers, and optional NVMe FC/NVMET/debugfs configuration.

## Integration Points
Nearly every `lpfc` implementation object built by the Makefile includes or relies on this header. `struct lpfc_hba` is the driver-wide anchor connecting PCI resources, SLI queues, mailbox state, HBA/vport lists, SCSI buffer pools, NVMe/NVMET ports, debugfs, VMID, RAS, congestion management, timers, worker thread state, and firmware/hardware capabilities. `struct lpfc_vport` bridges FC transport vports, node discovery lists, nameserver state, VMID state, and SCSI/NVMe local-port integration. The helper accessors let SLI3 and SLI4 implementation paths share higher-level completion logic.

## Risks
This header is a high-blast-radius ABI within the driver; changing struct layout or flag meanings affects initialization, interrupt, discovery, SCSI, NVMe, debugfs, and error paths. Several structures mirror firmware or hardware layouts, especially VPD and congestion information, so alignment and endian fields must remain compatible. Inline MMIO helpers treat all-ones reads as I/O errors, which is important for PCI removal paths. Feature flags span HBA, vport, link, and load state, making bit ownership and locking discipline critical.

## Test/Build Signals
Build signals include successful compilation of all `lpfc-objs` across SLI3/SLI4, debugfs on/off, NVMe FC on/off, and NVMET configurations. Runtime signals include correct adapter probe state in `struct lpfc_hba`, vport discovery reaching ready, heartbeat/error-attention worker events, SCSI and NVMe queue operation within configured segment limits, VMID enablement behavior, congestion-management statistics updates, and correct completion decoding on both legacy IOCB and SLI4 WQE/WCQE paths.
