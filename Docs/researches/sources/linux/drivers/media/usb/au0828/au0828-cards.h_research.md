# Research: sources/linux/drivers/media/usb/au0828/au0828-cards.h

## Purpose
This header assigns numeric board IDs used by AU0828 board tables and USB ID matching.

## Important APIs/data structures
It defines constants for unknown, Hauppauge HVR950Q, HVR850, DViCO FusionHDTV7, HVR950Q MXL, Hauppauge Woodbury, Impact VCB-e, and HVR1265 boards.

## Control flow
There is no executable flow. USB probe receives a board ID through `id->driver_info`, then uses it as an index into `au0828_boards[]`.

## Dependencies
The header has no includes and is consumed by `au0828.h`, `au0828-cards.c`, and feature-specific source files that switch on `dev->boardnr`.

## Integration points
Board IDs coordinate `au0828_usb_id_table[]`, board templates, GPIO setup, tuner callbacks, DVB attach logic, and RC registration behavior.

## Risks
Renumbering these constants breaks USB ID `driver_info` values and all switch statements. New boards must be added in sync with `au0828_boards[]` and any feature-specific attach logic.

## Test/build signals
Compile-time checks are limited, so runtime probe on each board class is the strongest validation. Logs should show the expected board name and attach the correct tuner/frontend.
