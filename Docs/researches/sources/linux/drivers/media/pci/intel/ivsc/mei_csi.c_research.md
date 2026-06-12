# Research: sources/linux/drivers/media/pci/intel/ivsc/mei_csi.c

## Purpose
This file implements the IVSC CSI MEI client and exposes it as a V4L2 subdevice bridge. It controls CSI-2 link ownership, configures lane count and link frequency, forwards stream-on/off to the remote sensor, and reports IVSC privacy state through a V4L2 control.

## Important APIs/Data Structures
Important structures are `struct csi_link_cfg`, `struct csi_cmd`, `struct csi_notif`, and `struct mei_csi`. Command IDs include `CSI_SET_OWNER`, `CSI_SET_CONF`, and `CSI_PRIVACY_NOTIF`. The V4L2 subdev uses two pads, default media-bus format state, subdev video/pad ops, async notifier ops, and a read-only `V4L2_CID_PRIVACY` control.

## Control Flow
Probe verifies an IPU6 PCI device exists, initializes the IPU bridge, parses fwnode endpoints, registers an async notifier for the upstream sensor, enables the MEI client, sets up the subdev, initializes controls and pads, finalizes state, registers the subdev, and enables runtime PM. On stream-on, it reads the remote link frequency, switches CSI ownership to host, sends link configuration, waits briefly for firmware readiness, and starts the remote subdev. On stream-off, it stops the remote subdev and returns link ownership to IVSC.

## Dependencies
The file depends on MEI client bus, PCI lookup against the IPU6 table, IPU bridge, V4L2 async/subdev/fwnode/control APIs, media entity helpers, runtime PM, completions, mutexes, and UUID matching.

## Integration Points
The ACE driver creates a PM device link to this CSI device. The media graph links the remote sensor source pad to the CSI sink pad. Downstream camera pipeline components see this driver as a V4L2 bridge subdevice.

## Risks
The command protocol allows one outstanding command and relies on matching response command IDs. Privacy status `-1` is translated into privacy-on without failing the command. Endpoint lane counts must match across sink and source fwnodes, and stream teardown should return link ownership even when remote stream calls fail.

## Test/Build Signals
Build signals include MEI driver registration and `INTEL_IPU_BRIDGE` namespace import. Runtime signals include successful fwnode parsing, async sensor binding, subdev registration, valid link frequency, CSI owner/config command completions, and privacy control updates from firmware notifications.
