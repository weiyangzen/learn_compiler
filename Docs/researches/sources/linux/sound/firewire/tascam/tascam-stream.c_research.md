# Research: sources/linux/sound/firewire/tascam/tascam-stream.c

## Purpose
This file manages TASCAM duplex streaming, including clock control, channel enable registers, isochronous resource allocation, session start/finish, AMDTP domain lifecycle, and stream lock notifications.

## Important APIs/Data Structures
Exports include clock getters, stream init/update/destroy/reserve/start/stop, and lock helpers. It uses `struct snd_tscm`, `fw_iso_resources`, `amdtp_stream`, `amdtp_domain`, and TASCAM register offsets defined in `tascam.h`.

## Control Flow
Clock reads poll the clock status register until a valid status mask appears. Clock setting writes base-rate/multiplier/source bits and updates multiplex mode. Reservation stops any old session, frees resources, sets the requested rate, allocates TX/RX resources, configures domain periods, and records whether a long TX startup skip is needed. Start refreshes resources after bus generation changes, writes stream-format/channel/session registers, adds both streams to the AMDTP domain, starts with replay and optional long skip, and waits up to four seconds. Stop tears down domain, session, resources, and skip state when no substreams remain.

## Dependencies
The file depends on FireWire transactions, isochronous resource APIs, AMDTP domain APIs, TASCAM AMDTP initialization/parameter functions, and model specs from `tascam.h`.

## Integration Points
`tascam-pcm.c` calls reservation and start/stop. `tascam.c` initializes and updates streams on probe/bus reset. `amdtp-tascam.c` supplies the protocol callbacks for streams created here.

## Risks
Many session writes are required in order; partial failures fall back to stop/finish but cleanup writes ignore errors. Clock status can return `-EAGAIN` during intermediate device states. RX resources are allocated at fixed `SCODE_400` while TX uses parent max speed, so assumptions differ by direction.

## Test/Build Signals
No local tests exist. Runtime validation includes rate changes, bus reset recovery, duplex streaming readiness, long-skip behavior after rate changes, and correct lock-status hwdep notifications.
