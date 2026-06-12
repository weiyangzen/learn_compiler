# Research: sources/linux/include/uapi/linux/atmppp.h

## Purpose
`atmppp.h` defines the PPP-over-ATM backend attachment structure and encapsulation constants.

## Important APIs/Data Structures
Encapsulation constants are autodetect, VC multiplexed, and LLC. `struct atm_backend_ppp` carries the backend identifier, encapsulation type, and PPP channel file descriptor used to attach PPP to an ATM VC.

## Control Flow
Userspace creates/configures a PPP channel, opens an ATM VC, and uses ATM backend selection with `atm_backend_ppp` to bind PPP framing over the ATM connection.

## Dependencies
The header includes `linux/atm.h`.

## Integration Points
It integrates PPPoATM tools with the ATM backend framework and PPP subsystem.

## Risks
Encapsulation mismatch prevents peer communication. File descriptor lifetime and backend attachment ordering must be correct.

## Test/Build Signals
Signals include PPPoATM tool compilation, VC and LLC encapsulation interop tests, backend attach/detach tests, and invalid fd/encapsulation negative tests.
