# Research: sources/linux/drivers/media/dvb-frontends/drxd_map_firm.h

## Purpose
Register and bitfield map for the DRXD firmware/hardware interface. It supplies the symbolic addresses, masks, preset values, and command constants used by both the static firmware tables and `drxd_hard.c` register programming.

## Important APIs/Data Structures
- HI service/register macros cover command execution, mailbox, reset/config keys, I2C bridge control, and user RAM locations.
- SC RAM macros cover command parameters, lock bits, operation parameter encoding, bandwidth, sample-rate scan, impulse response, equalizer gains, and driver-version storage.
- FE, FT, CP, CE, EQ, EC, OC, CC, and LC macros provide block-specific register addresses and bit masks for frontend gain, timing, carrier/equalizer, error correction, output control, clocks, and loop control.
- B1-specific macros use `B_` prefixes for the expanded B1 address map while unprefixed names represent the A2 map or shared addresses.
- No structs or functions are declared; this file is pure preprocessor data.

## Control Flow
There is no runtime control flow in this header. It controls runtime behavior indirectly by determining the numeric addresses and masks emitted into `drxd_firm.c` tables and used in `Read16()`, `Write16()`, `Read32()`, and `Write32()` calls from `drxd_hard.c`.

## Dependencies
- Requires only the C preprocessor and include guards.
- Is included through `drxd_firm.h`, so all DRXD firmware tables and hard-driver logic share the same register vocabulary.
- The comments state this is a reduced form of a much larger original generated/register map; missing removed symbols must be restored from history if future driver changes need them.

## Integration Points
- `drxd_firm.c` uses these macros to encode table addresses and patch destinations.
- `drxd_hard.c` uses them for every direct hardware access, including chip identification, processor start/stop, AGC, MPEG output, bandwidth setup, lock reads, and clock correction.
- The `B_` prefix convention is a major integration boundary between A2 and B1 hardware paths selected in `SetDeviceTypeId()`.

## Risks
- A wrong numeric macro silently redirects I2C reads/writes to the wrong hardware register and can break initialization without a compiler warning.
- Mask/value pairs must match register width and semantics; incorrect masks can preserve or clear unrelated hardware bits.
- Because this is a pruned map, adding code that references absent registers requires careful restoration rather than inventing constants.
- Mixed A2/B1 register use is easy to get wrong because many names are similar and some functions intentionally branch on `state->type_A`.

## Test/Build Signals
- Build signal: missing macro definitions fail compilation in `drxd_firm.c` or `drxd_hard.c`.
- Runtime signal: chip identification, firmware table writes, and tuning all exercise this map; bad constants show as failed init, SC command errors, no lock, or malformed MPEG output.
- Hardware regression signal: successful locks on both A2 and B1 devices are needed to validate both unprefixed and `B_` prefixed address groups.
