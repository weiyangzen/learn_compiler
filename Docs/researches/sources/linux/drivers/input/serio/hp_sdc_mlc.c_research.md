# Research: sources/linux/drivers/input/serio/hp_sdc_mlc.c

## Purpose
`hp_sdc_mlc.c` is the glue layer connecting the generic HIL MLC state machine to HP SDC hardware. It translates HIL MLC input/output callbacks into SDC transactions and turns raw SDC HIL interrupts into `hil_mlc` packets.

## Important APIs/data structures
The file owns one static `hil_mlc hp_sdc_mlc` and one private state block containing an emulated test-mode flag, a reusable `hp_sdc_transaction`, transaction sequence storage, and `got5x` state for decoding two-part HIL status/data messages. It implements the `hil_mlc` callbacks `hp_sdc_mlc_in()`, `hp_sdc_mlc_out()`, and `hp_sdc_mlc_cts()`.

## Control flow
Module init fills the `hil_mlc` callbacks, registers the MLC with `hil_mlc_register()`, and claims the raw HIL hook with `hp_sdc_request_hil_irq()`. Raw SDC HIL interrupts call `hp_sdc_mlc_isr()`, which accumulates HIL packets, handles SDC error/status cases, checks packet matches, releases `mlc->isem`, and schedules the MLC tasklet. Output from the MLC is encoded into `HP_SDC_ACT_*` transaction sequences, either as loop-control writes or as `HP_SDC_CMD_DO_HIL` commands.

## Dependencies
The file depends directly on `<linux/hil_mlc.h>` and `<linux/hp_sdc.h>`, plus semaphores and module infrastructure. It assumes the lower `hp_sdc` transaction queue and raw HIL IRQ hook are available.

## Integration points
This is the primary bridge between `hp_sdc.c` and `hil_mlc.c`. It registers with both layers and must keep their semaphore conventions aligned: `osem` for output completion, `isem` for input completion, and `csem` for controller/loop clear-to-send polling.

## Risks
The ISR contains special decoding for SDC HIL status bytes and warns about unexpected SDC loop reconfiguration. The private transaction object is reused, so concurrent output paths depend on the MLC semaphores and SDC queue discipline. Test-mode emulation injects synthetic packets and can hide hardware behavior.

## Test/build signals
A healthy runtime shows `Registering the System Domain Controller's HIL MLC`, successful raw HIL IRQ registration, and subsequent `HIL_SERIO*` ports from `hil_mlc.c`. Failures appear as denied raw HIL hook requests, MLC unregister errors, HIL overflow, or unknown HIL error status logs.
