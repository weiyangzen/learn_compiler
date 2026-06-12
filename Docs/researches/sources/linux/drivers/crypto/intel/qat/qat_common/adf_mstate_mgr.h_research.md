# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_mstate_mgr.h

## Purpose
Declares the migration-state manager format, preamble/section identifiers, callback types, and public constructors/utilities.

## Important APIs/Data Structures
Defines `struct adf_mstate_mgr`, `struct adf_mstate_preh`, `struct adf_mstate_vreginfo`, callback typedefs, and the full manager API surface.

## Control Flow
Header only; section IDs organize migration content into major blocks (`ETRBAR`, `MISCBAR`, `EXTBAR`, `GENER`, `CONFIG`) and smaller per-section sub-IDs.

## Dependencies
No heavy includes; it is intended as a small contract header for migration-state producers and consumers.

## Integration Points
Used by migration-capable PF/VF code to build and interpret shared state blobs.

## Risks
String IDs and struct layouts form an implicit wire format; changing them breaks compatibility unless version handling is updated.

## Test/Build Signals
Build compatibility across migration users and successful remote-state parsing are the main signals.
