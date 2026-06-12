# Research: sources/linux/include/scsi/viosrp.h

## Purpose
Defines IBM virtual I/O SRP protocol structures used on RPA/iSeries/pSeries logical partitions. It wraps standard SRP IUs with Command/Response Queue (CRQ) metadata and defines management datagrams (MADs) used for adapter info, capabilities, errors, and fast-fail behavior.

## Important APIs/Data Structures
Important definitions include `SRP_VERSION`, maximum IU/location sizes, `union srp_iu`, CRQ header/format/status enums, `struct viosrp_crq`, MAD type/status/capability enums, `struct mad_common`, per-MAD payload structs, `union mad_iu`, `union viosrp_iu`, `struct capabilities`, and `struct mad_adapter_info_data`. These structures are architected protocol ABI and include big-endian fields for interpartition communication.

## Control Flow
A VIOSRP exchange places an SRP or MAD IU in memory and passes its transfer address and length through a CRQ entry. CRQ initialization messages establish the queue, command/response entries carry SRP or management payloads, and transport events report non-command conditions. MADs extend normal SRP by allowing the client to post requests that the server can complete asynchronously, advertise capabilities, and exchange adapter metadata.

## Dependencies
Includes `<scsi/srp.h>` and depends on its SRP IU layouts. It also depends on Linux fixed-width and endian-qualified integer types that are transitively available through the SRP header.

## Integration Points
Used by IBM virtual SCSI client/server drivers to communicate across logical partitions. The CRQ format bridges hypervisor queue mechanics with standard SRP command semantics, while the MAD structures provide platform-specific management operations that other operating systems must also understand.

## Risks
The header warns that the structures are architected and must not be changed without breaking compatibility with Linux, AIX, OS/400, and other peers. Risks include endian conversion mistakes, mismatched IU lengths, capability flag disagreement, and assuming server-initiated async messages can occur without the empty-IU mechanism.

## Test/Build Signals
Build signals are successful compilation of virtual SCSI SRP client/server users. Runtime signals include CRQ initialization completion, successful SRP login and command responses, correct handling of VIOSRP status codes, adapter-info MAD exchange, and capability negotiation across partition migration or reconnect scenarios.
