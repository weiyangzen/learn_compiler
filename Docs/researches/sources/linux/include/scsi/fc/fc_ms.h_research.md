# Research: sources/linux/include/scsi/fc/fc_ms.h

## Purpose
`fc_ms.h` defines Fibre Channel Management Service and FDMI request codes, attribute type/length constants, and packed request payload structures for registering and querying HBA and port management data.

## Important APIs/Data Structures
Constants define the FDMI common transport subtype and FDMI versions. `enum fc_fdmi_req` defines get/register/deregister operations for HBA and port lists/attributes. `enum fc_fdmi_hba_attr_type` and `enum fc_fdmi_port_attr_type` define standardized attribute IDs, with matching length macros for common string, WWN, numeric, and FC-4 fields.

Wire structures include `fc_fdmi_hba_identifier`, `fc_fdmi_port_name`, variable-length `fc_fdmi_attr_entry`, `fs_fdmi_attrs`, registered port list `fc_fdmi_rpl`, and request payloads for RHBA, RHAT, RPRT, RPA, DPRT, DPA, DHAT, and DHBA.

## Control Flow
FDMI clients build Common Transport requests with the FDMI subtype and one of the request codes. Register operations combine HBA/port identifiers with a variable-length attribute block. Query operations request lists or attributes by identifier. Deregister operations send only the relevant HBA or port identifiers, optionally with attribute blocks.

## Dependencies
The header uses Linux types and packed structures. It is conceptually tied to FC-GS Common Transport headers and management server exchanges but does not include those headers directly.

## Integration Points
`libfc.h` includes this header for local-port FDMI states such as RHBA, RPA, DHBA, and DPRT. FC management-server registration code uses these payload structures when advertising host and port attributes.

## Risks
Many structures contain flexible arrays or one-element variable arrays, so callers must size allocations carefully. Attribute length constants must match the attribute type and include protocol-required padding/headers as expected by FDMI peers. Packed big-endian fields require conversion.

## Test/Build Signals
Build signals include FDMI registration code compiling request payload construction. Runtime signals include successful HBA/port registration with management servers, correct attribute lengths, accepted deregistration, and compatibility with switches expecting FDMI v1 or v2 payloads.
