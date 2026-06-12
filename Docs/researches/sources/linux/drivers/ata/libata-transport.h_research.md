# Research: sources/linux/drivers/ata/libata-transport.h

## Purpose
`libata-transport.h` is the small internal header that exposes the transport-class interface implemented by `libata-transport.c` to the rest of libata. It exists to publish the transport template and the add/delete/init/exit entry points without dragging transport implementation details into unrelated code.

## Important APIs/Data Structures
- `extern struct scsi_transport_template ata_scsi_transportt;`
- `int ata_tlink_add(struct ata_link *link);`
- `void ata_tlink_delete(struct ata_link *link);`
- `__init int libata_transport_init(void);`
- `void __exit libata_transport_exit(void);`
- There are no local data structures; the header is purely declarative.

## Control Flow
- No executable control flow exists in the header itself.
- The declarations define the integration path used during libata initialization and topology management:
  - init/exit wire module-level setup and teardown,
  - link add/delete expose the transport-device lifecycle hooks,
  - `ata_scsi_transportt` lets SCSI host registration reference the transport template.

## Dependencies
- Assumes prior visibility of libata core types like `struct ata_link`; in practice it is included from libata implementation files that already include the broader libata headers.
- The exported template type comes from the SCSI transport layer.

## Integration Points
- Included by `libata-transport.c` and by any libata implementation file that needs to access transport init/exit or the SCSI transport template.
- Serves as the declaration-side counterpart to the registration and sysfs logic in `libata-transport.c`.

## Risks
- Because the header is tiny, its main risk is declaration drift: if function prototypes or the exported template name change in the implementation without a matching header update, build failures or subtle mismatches follow.
- The header relies on surrounding include order for type visibility, so moving it into a different include context without the usual libata headers could expose incomplete-type issues.

## Test/Build Signals
- Build success is the main signal: all users of transport init/exit, link add/delete, and `ata_scsi_transportt` must compile and link against the declarations here.
- Runtime behavior is indirect and verified through transport-class registration, sysfs ATA topology exposure, and successful SCSI host registration that references `ata_scsi_transportt`.
