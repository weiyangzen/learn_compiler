# Research: sources/linux/drivers/media/pci/cx23885/altera-ci.c

## Purpose
Implements the optional Altera FPGA Common Interface support module for NetUP Dual DVB-T/C RF CI cards, including CAM access, CI slot status, tuner reset, and hardware PID filter interception.

## Important APIs/Data Structures
Exports `altera_ci_init`, `altera_ci_release`, `altera_ci_irq`, and `altera_ci_tuner_reset`. Key structures are `struct fpga_internal`, `struct altera_ci_state`, `struct netup_hw_pid_filter`, and `struct fpga_inode`. It registers `struct dvb_ca_en50221` callbacks and replaces DVB demux feed callbacks for hardware PID filtering.

## Control Flow
Initialization finds or creates a shared FPGA internal node, registers a CI slot with EN50221, initializes a hardware PID filter, programs FPGA registers, starts status work, and enables TS output/interrupts. CAM reads and writes serialize on `fpga_mutex` and use the supplied `fpga_rw` callback. IRQ handling schedules work that reads CI status and updates slot state. Feed start/stop calls update PID filter bits and then call the saved demux callbacks.

## Dependencies
Depends on DVB demux/frontend/CA APIs, module parameters, workqueues, mutexes, and board-provided `altera_ci_config` callbacks from `altera-ci.h`.

## Integration Points
Called from cx23885 NetUP board setup paths. `cx23885-cards.c` also calls `altera_ci_tuner_reset` and can route FPGA IRQs through `altera_ci_irq`.

## Risks
The global `fpga_first_inode` list has no global lock, so concurrent init/release paths would be fragile. Release paths manipulate shared counters and can free `internal`; ordering bugs could become use-after-free issues. PID filter replacement must restore original demux callbacks exactly.

## Test/Build Signals
Build requires `CONFIG_MEDIA_ALTERA_CI`. Runtime signals include CI registration success, CAM present/ready polling, PID filter behavior during DVB feeds, tuner reset success, and absence of FPGA access races.
