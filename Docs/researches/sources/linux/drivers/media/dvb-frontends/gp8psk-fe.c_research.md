# Research: sources/linux/drivers/media/dvb-frontends/gp8psk-fe.c

## Purpose
`gp8psk-fe.c` implements the DVB frontend facade for Genpix USB DVB-S/Turbo-FEC/8PSK hardware. It translates DVB frontend operations into device-specific USB control callbacks supplied by the parent driver.

## Important APIs/Data Structures
`struct gp8psk_fe_state` embeds `struct dvb_frontend`, stores parent `gp8psk_fe_ops`, private callback context, revision flag, cached lock/SNR, and status polling cadence. `gp8psk_fe_attach()` is the public constructor. The static `gp8psk_fe_ops` table advertises DVB-S plus Turbo-FEC capability and SEC operations.

## Control Flow
Attach validates callback pointers, allocates state, copies frontend ops, and records whether the device is revision 1. Tuning builds a 10-byte command containing symbol rate, frequency in Hz, modulation mode, and FEC mapping. It normalizes legacy DVB-S plus 8PSK requests to `SYS_TURBO`, rejects unsupported delivery systems/modulations, reloads firmware on rev1 when switching away from DCII, optionally clears tuner mode, and sends `TUNE_8PSK`. Status polling is throttled using `jiffies`; reads fetch lock and six signal-strength bytes, cache SNR, and adjust polling interval depending on lock. SEC callbacks send DiSEqC, burst, tone, voltage, high-voltage, and Dish legacy commands through the parent `out()` callback.

## Dependencies
The file depends on `gp8psk-fe.h` command IDs and callback ABI, DVB frontend types, jiffies/time helpers, and module parameter support.

## Integration Points
The USB driver owns transport and passes `in`, `out`, and `reload` callbacks plus its private context. Userspace interacts through normal DVB frontend ioctls, while the parent receives GP8PSK command IDs.

## Risks
Many parent callback return values are ignored, especially status reads and tuning command send. DiSEqC burst comments say the commands are likely wrong. The code mutates `c->delivery_system` for backward compatibility, which can surprise callers. Signal strength is a simple SNR scaling and BER/uncorrected blocks are unsupported zeros.

## Test/Build Signals
`gp8psk_fe_attach` is exported GPL. Tests should mock callback transport, verify command bytes for DVB-S QPSK and Turbo modes, exercise invalid modulation paths, confirm status polling intervals, and validate SEC command IDs and error propagation.
