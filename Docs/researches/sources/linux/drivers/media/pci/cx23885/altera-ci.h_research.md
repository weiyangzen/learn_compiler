# Research: sources/linux/drivers/media/pci/cx23885/altera-ci.h

## Purpose
Defines the public interface and GPIO bit masks for the optional Altera FPGA CI module used by cx23885 NetUP boards.

## Important APIs/Data Structures
Defines MC417-style bit masks such as `ALT_DATA`, `ALT_TDI`, `ALT_TDO`, `ALT_TCK`, `ALT_RDY`, `ALT_RD`, `ALT_WR`, `ALT_AD_RG`, and `ALT_CS`. Defines `struct altera_ci_config` with main device pointer, DVB adapter pointer, demux pointer, and `fpga_rw` callback. Declares or stubs `altera_ci_init`, `altera_ci_release`, `altera_ci_irq`, and `altera_ci_tuner_reset`.

## Control Flow
When `CONFIG_MEDIA_ALTERA_CI` is reachable, callers link to real module functions. Otherwise inline stubs warn and return neutral values.

## Dependencies
Depends on `struct dvb_demux`, Kconfig symbol reachability, and kernel logging through `pr_warn`.

## Integration Points
Included by `cx23885-cards.c` and implemented by `altera-ci.c`. It lets the base cx23885 driver compile whether the optional CI module is enabled or not.

## Risks
Disabled stubs return success-like values for init/reset, which may hide missing CI functionality until runtime. Callback users must pass valid adapter/demux pointers because the implementation assumes them.

## Test/Build Signals
Build matrix should cover both reachable and disabled `CONFIG_MEDIA_ALTERA_CI`. Runtime signals include warning logs when disabled and successful CI attachment when enabled.
