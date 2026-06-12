# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_hal.c

## Purpose
- Programs the Nitrox hardware blocks after software queues are allocated: EMU, NPS core and packet units, AQM rings, POM, RNM, EFL, BMI, BMO, LBC, mailbox interrupts, and hardware capability discovery.

## Important APIs/Data Structures
- Queue/ring setup helpers include `reset_pkt_input_ring()`, `enable_pkt_input_ring()`, `reset_pkt_solicit_port()`, `enable_pkt_solicit_port()`, `reset_aqm_ring()`, and `enable_aqm_ring()`.
- Unit configurators include `nitrox_config_emu_unit()`, `nitrox_config_pkt_input_rings()`, `nitrox_config_pkt_solicit_ports()`, `nitrox_config_nps_core_unit()`, `nitrox_config_nps_pkt_unit()`, `nitrox_config_aqm_unit()`, `nitrox_config_pom_unit()`, `nitrox_config_rand_unit()`, `nitrox_config_efl_unit()`, `nitrox_config_bmi_unit()`, `nitrox_config_bmo_unit()`, and `nitrox_config_lbc_unit()`.
- Discovery helpers `config_nps_core_vfcfg_mode()` and `nitrox_get_hwinfo()` derive PF/VF mode and partname/core counts from fuse and reset registers.

## Control Flow
- Most functions follow a hardware-prescribed sequence: disable block, poll for quiescence, clear counters, program base/size/threshold registers, then re-enable and enable interrupts.
- `nitrox_get_hwinfo()` reads reset and fuse CSRs to compute frequency, active core counts, ZIP availability, and a synthesized part name.
- `enable_pf2vf_mbox_interrupts()` and `disable_pf2vf_mbox_interrupts()` manipulate the mailbox interrupt masks used by SR-IOV support.

## Dependencies
- Depends on `nitrox_dev.h`, `nitrox_csr.h`, and `nitrox_hal.h`.
- Uses udelay/usleep polling and the CSR read/write helpers from `nitrox_dev.h`.

## Integration Points
- Consumed by main device bring-up code outside this subset.
- Queue address programming depends on `nitrox_lib.c` having already allocated and aligned the software queue memory.
- Error recovery paths in `nitrox_isr.c` call helpers like `enable_pkt_input_ring()`, `enable_pkt_solicit_port()`, and `invalidate_lbc()`.

## Risks
- The configuration order is hardware-sensitive; skipping a reset/poll/clear step can leave rings partially enabled or stale.
- Poll loops use bounded retries without explicit failure propagation in many helpers, so hardware that never reaches the expected state can still continue into later programming.
- Part-name synthesis is derived from fuse interpretation and encodes product assumptions locally.

## Test/Build Signals
- Build signal: successful linkage against the CSR unions and device helpers.
- Runtime signal: queue/ring activity, interrupt delivery, mailbox operation, and accurate hardware reporting all depend on this file’s configuration sequences working.
