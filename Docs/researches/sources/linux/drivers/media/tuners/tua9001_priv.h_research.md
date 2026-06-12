# Research: sources/linux/drivers/media/tuners/tua9001_priv.h

## Purpose
Provides private structures and includes needed by the TUA9001 implementation.

## Important APIs/Data Structures
`struct tua9001_reg_val` is a simple register/value pair with an 8-bit register and 16-bit value. `struct tua9001_dev` stores the owning DVB frontend, I2C client, and regmap pointer used by all operations.

## Control Flow
There is no runtime control flow in this header. It supports table-driven initialization and parameter programming in `tua9001.c`.

## Dependencies
Includes the public `tua9001.h`, Linux 64-bit math helpers, and regmap. Those dependencies mirror the implementation's frequency calculation and register-write model.

## Integration Points
The private state is assigned to `fe->tuner_priv` in probe and later recovered by tuner ops. The register/value structure is used for fixed initialization tables and short parameter write sequences.

## Risks
Because this header is private to the driver, external users should not include or depend on these structures. Lifetime of `struct tua9001_dev` must remain aligned with both I2C client data and frontend `tuner_priv`.

## Test/Build Signals
Compile coverage should catch regmap and math include issues. Runtime issues usually surface through null private state, failed regmap writes, or callbacks operating on freed frontend state.
