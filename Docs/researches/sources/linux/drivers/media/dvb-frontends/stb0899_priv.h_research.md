# Research: sources/linux/drivers/media/dvb-frontends/stb0899_priv.h

## Purpose
`stb0899_priv.h` defines private enums, state structures, debug/bitfield helpers, and internal function prototypes shared between `stb0899_drv.c` and `stb0899_algo.c`. It is the internal contract for the STB0899 driver implementation.

## Important APIs and Data Structures
- Debug levels `FE_ERROR` through `FE_DEBUGREG` and `dprintk()` implement verbosity-gated logging using the module `verbose` pointer stored in state.
- Bit helpers include `STB0899_GETFIELD()`, `STB0899_SETFIELD()`, and `STB0899_SETFIELD_VAL()`, which depend on register field macros from `stb0899_reg.h`.
- `enum stb0899_status` describes acquisition states for DVB-S and DVB-S2, from AGC/timing/carrier/data states to DVB-S2 demod/FEC lock states.
- `enum stb0899_modcod`, `enum stb0899_frame`, `enum stb0899_alpha`, and `enum stb0899_fec` encode DVB-S2 and DVB-S operating modes.
- `struct stb0899_params` stores requested frequency, symbol rate, and FEC.
- `struct stb0899_internal` stores derived runtime acquisition state, tuner offsets/bandwidth, loop timing, lock state, DVB-S2 AGC/UWP/CSM parameters, modcod, pilots, frame length, and error control snapshots.
- `struct stb0899_state` is the driver-private frontend object with I2C adapter, config, embedded frontend, verbosity, internal state, cached delivery/params, DiSEqC receive frequency, and search mutex.

## Control Flow
`stb0899_drv.c` allocates and owns `struct stb0899_state`, fills config/I2C/frontend fields in attach, updates `delsys` and `params` before search, and initializes `internal` in init/search paths. `stb0899_algo.c` mutates `internal` heavily during acquisition. The prototypes at the end let the algorithm file use register helpers and let the driver file call algorithm entry points.

## Dependencies
This header includes `<media/dvb_frontend.h>` and `stb0899_drv.h`. It expects register field macros from `stb0899_reg.h` to be available in translation units that use `STB0899_GETFIELD` or `STB0899_SETFIELD_VAL`.

## Integration Points
The private header is the main integration point between the STB0899 driver's two C files. It also standardizes access to S2 register reads via `STB0899_READ_S2REG(DEVICE, REG)`, which expands register names into base and offset macros.

## Risks
- Field-setting macros evaluate and assign through macro arguments; misuse can be hard to debug.
- `struct stb0899_internal` contains many stale-sensitive fields. Search paths must initialize the relevant subset before algorithm calls.
- The `search_lock` field exists in state but is not visibly used in the scoped files, so concurrent search/status behavior relies on DVB core serialization or external assumptions.
- The private header exposes many internals to any file that includes it; accidental coupling is easy.

## Test and Build Signals
Build coverage should compile both `stb0899_drv.c` and `stb0899_algo.c` with this header and `stb0899_reg.h`. Runtime signals are coherent transitions in `internal->status`, correct `internal->lock` use by status/statistics reads, and debug output gated by the `verbose` module parameter without format or field macro issues.
