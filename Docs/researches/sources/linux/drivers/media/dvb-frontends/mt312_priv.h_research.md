# Research: sources/linux/drivers/media/dvb-frontends/mt312_priv.h

## Purpose
This private header defines the MT312-family register address enum and model id enum used by the Zarlink DVB-S driver.

## Important APIs/data structures
- `enum mt312_reg_addr` names QPSK, FEC, LNB, SNR, BER, uncorrected block, AGC, reset, DiSEqC, symbol-rate, Viterbi, monitor, hardware-control, and configuration registers.
- `enum mt312_model_id` defines `ID_VP310`, `ID_MT312`, and `ID_ZL10313`.
- Some register enum entries are explicitly marked ZL10313-only, such as `HW_CTRL` and `MPEG_CTRL`.

## Control flow
There is no executable control flow. `mt312.c` passes these enum constants to raw I2C read/write helpers and switches on model ids during attach, initialization, I2C gate control, and sleep.

## Dependencies
The header has no includes and relies only on C enum support. It is private to the MT312 implementation.

## Integration points
The register enum is the contract between the implementation and the hardware. Model ids read from the `ID` register select frontend naming, clock values, and chip-specific setup.

## Risks
`HW_CTRL = 84` and `MPEG_CTRL = 85` overlap with `VIT_ERRPER_M` and `VIT_ERRPER_L`, reflecting model-specific register meanings; generic code must not treat those addresses as simultaneously valid on every chip. Wrong enum values would break I2C register access across the driver.

## Test/build signals
Build signals are successful compilation of `mt312.c`. Runtime validation is attach detecting ids `1`, `3`, or `5`, model-specific initialization working, DiSEqC registers responding, and status/stat register reads returning plausible values.
