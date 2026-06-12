# Research: sources/linux/drivers/rpmsg/Kconfig

## Purpose
Defines RPMsg core, character/control/name-service interfaces, and platform transport driver options.

## Important APIs/Data Structures
Key symbols include `RPMSG`, `RPMSG_CHAR`, `RPMSG_CTRL`, `RPMSG_NS`, `RPMSG_MTK_SCP`, `RPMSG_QCOM_GLINK`, GLINK RPM/SMEM variants, `RPMSG_QCOM_SMD`, and `RPMSG_VIRTIO`.

## Control Flow
Transport options select `RPMSG`; virtio also selects name service and virtio support. Character/control options expose user-space endpoint creation and device files. Qualcomm GLINK base is hidden and selected by RPM/SMEM transports.

## Dependencies
Dependencies include remote platform support such as `MTK_SCP`, `MAILBOX`, `QCOM_SMEM`, `HAS_IOMEM`, `HAS_DMA`, `NET`, and `VIRTIO`.

## Integration Points
This file controls which RPMsg bus core pieces and transport implementations are compiled by the rpmsg Makefile.

## Risks
Misconfigured dependencies can omit user-space interfaces or required transport backends. Hidden symbols such as `RPMSG_QCOM_GLINK` depend on visible transport options to select them.

## Test/Build Signals
Kconfig test signals are expected symbol selections: MTK SCP selects RPMsg, GLINK RPM/SMEM select GLINK base, and virtio selects RPMsg name service and virtio.
