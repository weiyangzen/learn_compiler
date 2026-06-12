# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_vf_isr.c

## Purpose
Implements interrupt resource management for QAT virtual functions, including MSI allocation, top-half ISR dispatch, PF-to-VF message bottom halves, transport response tasklets, and asynchronous VF shutdown when the PF restarts.

## Important APIs/data structures
Exports `adf_disable_pf2vf_interrupts()`, `adf_vf_isr_resource_alloc()`, `adf_vf_isr_resource_free()`, `adf_flush_vf_wq()`, `adf_init_vf_wq()`, and `adf_exit_vf_wq()`. Uses `struct adf_vf_stop_data`, the global `adf_vf_stop_wq`, bank tasklets from `struct adf_etr_bank_data`, and PF/VF messaging helpers such as `adf_recv_and_handle_pf2vf_msg()` and `adf_vf2pf_notify_restart_complete()`.

## Control flow
Initialization allocates one MSI vector, sets up a PF2VF tasklet plus mutex, sets up a bank-0 response tasklet, and requests the IRQ. The ISR reads VF interrupt source and mask CSRs, filters masked sources, disables PF2VF interrupts before scheduling the PF2VF tasklet, and disables bundle interrupts before scheduling the transport response tasklet. PF restart messages clear the PF-running status bit and enqueue `adf_dev_stop_async()` on a workqueue; that worker notifies restart, brings the device down, re-enables PF2VF interrupts, and acknowledges restart completion back to the PF. Cleanup frees the IRQ, kills tasklets, and releases MSI vectors.

## Dependencies
Depends on PCI MSI APIs, workqueues, tasklets, transport internals, config headers, common driver helpers, and PF/VF mailbox support.

## Integration points
This file is the bridge between the VF PCI interrupt line and both transport completions (`adf_response_handler()`) and management/control-plane messaging from the PF. It assumes the VF transport uses bank 0 for bundle interrupts.

## Risks
The bank interrupt path is hard-wired to `etr_data->banks[0]`, so any future VF with multiple active banks would need explicit extension. Interrupt masking and reenabling are split across ISR, tasklet, and PF2VF handlers; mistakes there can either drop interrupts or cause storming. Shutdown sequencing also depends on the stop workqueue existing before restart messages arrive.

## Test/build signals
Build signals are the exported resource functions and successful linkage with PF/VF mailbox code. Runtime signals include MSI allocation success, visible PF restart handling, tasklet-driven response completion, and no repeated `failed to enable irq` or `Couldn't schedule stop` errors.
