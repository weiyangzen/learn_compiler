# Research: sources/linux/drivers/media/pci/cx23885/cimax2.c

## Purpose
Implements CIMax2 SP2 Common Interface support for NetUP Dual DVB-S2 CI style cx23885 boards, using I2C for CIMax control and MC417 GPIO cycles for CAM memory/control access.

## Important APIs/Data Structures
Exports EN50221 callbacks and lifecycle functions including `netup_ci_read_attribute_mem`, `netup_ci_write_attribute_mem`, `netup_ci_read_cam_ctl`, `netup_ci_write_cam_ctl`, `netup_ci_slot_reset`, `netup_ci_slot_shutdown`, `netup_ci_slot_ts_ctl`, `netup_ci_slot_status`, `netup_poll_ci_slot_status`, `netup_ci_init`, and `netup_ci_exit`. Main state is `struct netup_ci_state`.

## Control Flow
Initialization allocates state, chooses CI I2C address from transport port number, writes a 34-byte CIMax initialization sequence, registers EN50221 CA support, initializes status work, and schedules an initial status read. CAM operations set memory/control mode over I2C, drive address/data through MC417 GPIO registers under `gpio_lock`, and wait for ACK. PCI GPIO interrupts schedule work for each CI slot; work signals FR/DA IRQs and periodically refreshes insert/remove status.

## Dependencies
Depends on cx23885 register helpers, I2C transfers, DVB EN50221 APIs, workqueues, GPIO lock serialization, and PCI interrupt status bits.

## Integration Points
Built into `cx23885.o` and used by board-specific DVB/CI setup for NetUP-style CI ports. Header declarations expose the callbacks to other cx23885 files.

## Risks
CAM bus timing is tight and uses microsecond delays plus a 1 ms ACK timeout. I2C read/write helpers return `-1` rather than specific errno values in many cases. `netup_ci_exit` does not cancel pending work before freeing state.

## Test/Build Signals
Build coverage is through `cx23885.o`. Runtime signals include CIMax I2C initialization success, EN50221 registration, CAM reset/read/write operations, GPIO interrupt handling, and reliable CAM present/ready status.
