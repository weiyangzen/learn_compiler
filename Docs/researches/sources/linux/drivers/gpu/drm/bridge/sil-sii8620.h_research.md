# Research: sources/linux/drivers/gpu/drm/bridge/sil-sii8620.h

## Purpose
Defines the register map, bit masks, field masks, and value helpers for the Silicon Image SiI8620 Mobile HD/MHL transmitter used by `sil-sii8620.c`. It is a hardware-description header rather than an API implementation file.

## Important APIs/data structures
The file exports preprocessor symbols only. Major groups include system control and reset registers (`REG_SYS_CTRL1`, `REG_DPD`, `REG_PWD_SRST`), interrupt status/mask registers (`REG_FAST_INTR_STAT`, `REG_INTR*`, `REG_CBUS_INT_*`, `REG_CBUS_DISC_INTR0`), DDC/EDID registers (`REG_DDC_*`, `REG_EDID_*`), HDMI/TPI video and infoframe registers (`REG_TPI_*`, `REG_PKT_FILTER_*`, `REG_RX_HDMI_*`), MHL/CBUS status and command registers (`REG_MHL_*`, `REG_MSC_*`, `REG_CBUS_*`), eMSC/MDT burst registers (`REG_MDT_*`, `REG_EMSC*`), MHL3/eCBUS and CoC/DoC controls, and discovery controls/status. Helper macros such as `VAL_DISC_CTRL4()`, `VAL_RX_HDMI_CTRL2_IDLE_CNT()`, and `VAL_TPI_FORMAT()` encode field values.

## Control flow
There is no executable control flow. The operational flow is indirect: `sil-sii8620.c` includes this header and uses the register symbols in power sequencing, discovery setup, interrupt dispatch, MSC commands, EDID reads, MHL3 mode setup, and video start/stop paths. The high byte of each `REG_*` address aligns with the I2C page table in the C file.

## Dependencies
The header assumes Linux bit helpers such as `BIT()` are available through prior includes in the including C file. It also depends conceptually on the SiI8620 hardware register layout and MHL/HDMI protocol naming, but it includes no other headers itself besides its include guard.

## Integration points
Every low-level SiI8620 register access in `sil-sii8620.c` is expressed through these definitions. The C file's `sii8620_i2c_page[]` maps address high bytes to hardware I2C slave addresses, so register constants here must remain in sync with that page mapping. Interrupt bit definitions drive the fast interrupt vector and secondary handlers, while DDC, EDID, MSC, MDT, and TPI definitions support the driver's higher-level bridge, HPD, EDID, and video behavior.

## Risks
Because this is a macro-only hardware map, incorrect addresses or masks silently program the wrong hardware fields. Duplicate macro definitions are visible in the file, such as repeated `BIT_BIST_RESET` and `BIT_PKT_FILTER_0_DROP_GCP_PKT`, which may compile but indicate maintenance risk. Many reserved or poorly documented fields are represented as raw masks and magic values, so changes require hardware documentation or careful comparison against known-good sequences.

## Test/build signals
Build validation is mainly preprocessing and compilation of `sil-sii8620.c`; there are no standalone tests for this header. Runtime signals are indirect: successful chip identification, interrupt decoding, DDC/EDID reads, MHL discovery, eMSC/MDT burst handling, and video output all imply that the register constants are coherent with the hardware and the C file's page mapping.
