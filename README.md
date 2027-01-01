## What is this ?

These are the in-progress release notes for the "next" VPP release.

The next release number is determined from vXX.YY-rc0 tag that
has been laid on master branch. It may or may not be actual
release number, so do not take it as a commitment unless it
has been confirmed at the VPP Community meeting!

## How it works ?

There are two github actions, one which generates the RELEASE-GENERATED.md, and is run on a daily basis.
It automatically builds the release notes based on the information - commits and MAINTAINERS file -
from the VPP repository, and pushes the result to this repository.

The second action, which is run on push (thus also after the first one) or on demand, applies vXX.YY.sed command script to
the RELEASE-GENERATED.md, and puts it into RELEASE.md, which is rady to be merged into the VPP's RELEASE.md
file.  It also merges the HOW-IT-WORKS.md and RELEASE.md into README.md to save you an extra click.
It does not push the repo if there were no changes made, to avoid an infinite loop.

## How to edit ?

Clone this repo, edit the vXX.YY.sed file, submit a pull request,
or just push if you have the access.

Yes, you need to know sed, but it's probably just search-replace,
which are "s/what-to-search/what-to-replace-with/", so should not
be too hard hopefully.

WARNING: you might need to do a rebase if the RELEASE\* files get
updated by the automatic jobs in the meantime.
Just do: "git fetch; git rebase FETCH\_HEAD" if your push fails.

## Who do I give the kudos and complaints to ?

Andrew Yourtchenko ayourtch@gmail.com or @ayourtch on twitter

# Draft Release Notes below


@page release_notes_2702 Release notes for VPP 27.02

More than 1935 commits since the previous release, including 974 fixes.

## Release Highlights

These are the *DRAFT* release notes for the upcoming VPP 27.02 release, generated as on Fri Jan  1 08:07:46 UTC 2027.

HIGHLIGHTS-PLACEHOLDER

## Features

- AF PACKET Drivers
  - Allow af\_packet interfaces in YAML config ([dc413df41](https://github.com/fdio/vpp/commit/dc413df41))
- Binary API Libraries
  - Write times of a week as strings ([cf66f49c2](https://github.com/fdio/vpp/commit/cf66f49c2))
  - Get the API of one request message ([7df32af6a](https://github.com/fdio/vpp/commit/7df32af6a))
- Clang VPP Plugin
  - Add and integrate clang AST plugin ([2daf06d2d](https://github.com/fdio/vpp/commit/2daf06d2d))
- IAVF Device driver
  - Configurable rss hash fields ([4f725e930](https://github.com/fdio/vpp/commit/4f725e930))
- IBVERBS Device driver
  - Add generic ibverbs device driver ([47fa204b4](https://github.com/fdio/vpp/commit/47fa204b4))
- IGE Device driver
  - Add rx checksum offload ([bcc5b95d7](https://github.com/fdio/vpp/commit/bcc5b95d7))
  - Add tx checksum offload ([d2b1ccee1](https://github.com/fdio/vpp/commit/d2b1ccee1))
  - Add rx interrupt mode ([7a6f9dfd6](https://github.com/fdio/vpp/commit/7a6f9dfd6))
  - Add rss ([69fa80e9f](https://github.com/fdio/vpp/commit/69fa80e9f))
  - Add tcp segmentation offload ([2f94b0ac8](https://github.com/fdio/vpp/commit/2f94b0ac8))
  - Configurable rss hash fields ([5e02ba132](https://github.com/fdio/vpp/commit/5e02ba132))
  - Add I350 and I210 support ([d628c7126](https://github.com/fdio/vpp/commit/d628c7126))
- IXGE Device driver
  - Add Intel 10G native driver ([fa9f16e61](https://github.com/fdio/vpp/commit/fa9f16e61))
- Infrastructure Library
  - Add coherent physmem allocation ([f47fd843e](https://github.com/fdio/vpp/commit/f47fd843e))
  - Add styled\_text ([54661d7f6](https://github.com/fdio/vpp/commit/54661d7f6))
  - Add a strict YAML parser ([3599c897e](https://github.com/fdio/vpp/commit/3599c897e))
  - Add config schema ([02210c4d6](https://github.com/fdio/vpp/commit/02210c4d6))
  - Share the event log with other processes ([12169c45b](https://github.com/fdio/vpp/commit/12169c45b))
- Intel E8xx (ice) device driver
  - Add Intel E8xx native driver ([1a7edff22](https://github.com/fdio/vpp/commit/1a7edff22))
  - Configurable rss hash fields ([1456e722e](https://github.com/fdio/vpp/commit/1456e722e))
- Intel QuickAssist (qat) crypto device driver
  - Add Intel QuickAssist crypto driver ([cbe944815](https://github.com/fdio/vpp/commit/cbe944815))
- MLX5 Device driver
  - Add mlx5 device driver ([1f5b1a922](https://github.com/fdio/vpp/commit/1f5b1a922))
- Marvel Scalable mGig NICs Device driver
  - Add rx checksum offload ([b182aa30e](https://github.com/fdio/vpp/commit/b182aa30e))
  - Add tx checksum offload ([af21e8675](https://github.com/fdio/vpp/commit/af21e8675))
  - Add rx interrupt mode ([311b4f5d7](https://github.com/fdio/vpp/commit/311b4f5d7))
  - Add runtime rss configuration ([113717d2a](https://github.com/fdio/vpp/commit/113717d2a))
  - Add tcp segmentation offload ([79a495adc](https://github.com/fdio/vpp/commit/79a495adc))
  - Configurable rss hash fields ([d3ba2535c](https://github.com/fdio/vpp/commit/d3ba2535c))
- Marvell Octeon device drivers
  - Add RX interrupt mode ([226cadfaf](https://github.com/fdio/vpp/commit/226cadfaf))
  - Configurable rss hash fields ([17ba0324d](https://github.com/fdio/vpp/commit/17ba0324d))
- Plugins
  - AF\_XDP driver
    - Allow af\_xdp interfaces in YAML config ([f1ec2f76e](https://github.com/fdio/vpp/commit/f1ec2f76e))
  - BGP
    - Add BGP plugin ([6757edf9f](https://github.com/fdio/vpp/commit/6757edf9f))
    - Add multipath ([a34d94378](https://github.com/fdio/vpp/commit/a34d94378))
    - Add route reflection ([b5e8612ca](https://github.com/fdio/vpp/commit/b5e8612ca))
    - Add graceful restart ([05d26ed76](https://github.com/fdio/vpp/commit/05d26ed76))
    - Add large and extended communities ([58363e53c](https://github.com/fdio/vpp/commit/58363e53c))
    - Add a maximum number of prefixes ([02bf38cfd](https://github.com/fdio/vpp/commit/02bf38cfd))
    - Add add-path ([86431a1e3](https://github.com/fdio/vpp/commit/86431a1e3))
    - Add peers on IPv6 link-local addresses ([e4dd6ee30](https://github.com/fdio/vpp/commit/e4dd6ee30))
    - Add BFD ([f16df6f42](https://github.com/fdio/vpp/commit/f16df6f42))
    - Add update groups ([e65d8caac](https://github.com/fdio/vpp/commit/e65d8caac))
    - Add extended next hop encoding, RFC 8950 ([a973b3fcf](https://github.com/fdio/vpp/commit/a973b3fcf))
    - Add confederations, RFC 5065 ([9038523e6](https://github.com/fdio/vpp/commit/9038523e6))
  - Bidirectional Forwarding Detection (BFD)
    - Allow bfd section in YAML config ([137ecf2ac](https://github.com/fdio/vpp/commit/137ecf2ac))
    - Export sessions to other plugins ([ddc51ba79](https://github.com/fdio/vpp/commit/ddc51ba79))
  - Cisco Discovery Protocol
    - Add YAML config ([0690289e0](https://github.com/fdio/vpp/commit/0690289e0))
  - Crypto - OpenSSL
    - Add MD5 hash ([81de4ecfc](https://github.com/fdio/vpp/commit/81de4ecfc))
    - Add AES-128-CMAC ([6e9300700](https://github.com/fdio/vpp/commit/6e9300700))
  - Crypto - ipsecmb
    - Upgrade to ipsecmb v3.0.1 ([0069e7e19](https://github.com/fdio/vpp/commit/0069e7e19))
  - Crypto - native
    - Add AES-128-CMAC ([f0cdd5769](https://github.com/fdio/vpp/commit/f0cdd5769))
  - Crypto - sw\_scheduler
    - Allow its section in YAML config ([9902b8570](https://github.com/fdio/vpp/commit/9902b8570))
  - DDoS Filter
    - RFC 8955 FlowSpec filter for volumetric DDoS mitigation ([7a341bcd1](https://github.com/fdio/vpp/commit/7a341bcd1))
  - DPDK
    - Allow DPDK section in YAML config ([5de93db6e](https://github.com/fdio/vpp/commit/5de93db6e))
  - Echo
    - Merge udp-echo into echo plugin and add TCP echo ([75c0f1fd0](https://github.com/fdio/vpp/commit/75c0f1fd0))
    - Add TCP-AO to the TCP echo ([ea882e6e2](https://github.com/fdio/vpp/commit/ea882e6e2))
  - HSI
    - Time out idle tcp pairs ([cb7f8cefd](https://github.com/fdio/vpp/commit/cb7f8cefd))
  - HTTP
    - Add access logging ([5543ff579](https://github.com/fdio/vpp/commit/5543ff579))
  - IPIP
    - Allow ipip interfaces in YAML config ([4c872f8be](https://github.com/fdio/vpp/commit/4c872f8be))
  - IS-IS
    - Add IS-IS plugin ([121d8f2db](https://github.com/fdio/vpp/commit/121d8f2db))
  - Internet Key Exchange (IKEv2) Protocol
    - Add RFC 7427 digital signature authentication ([9ee8e35f9](https://github.com/fdio/vpp/commit/9ee8e35f9))
    - Tie a profile to the peers of one table ([3d473efe3](https://github.com/fdio/vpp/commit/3d473efe3))
    - Allow ikev2 section in YAML config ([139ee3126](https://github.com/fdio/vpp/commit/139ee3126))
    - Rekey the IKE SA from this side ([6e978b3de](https://github.com/fdio/vpp/commit/6e978b3de))
    - Send the local certificate with signatures ([ef8b39ce5](https://github.com/fdio/vpp/commit/ef8b39ce5))
    - Verify the peer certificate with a CA ([5e3699497](https://github.com/fdio/vpp/commit/5e3699497))
  - Link Layer Discovery Protocol (LLDP)
    - Add YAML config ([9a525accc](https://github.com/fdio/vpp/commit/9a525accc))
  - Load Balancer
    - Add NAT6\_NOPORT encap type ([dd528ee79](https://github.com/fdio/vpp/commit/dd528ee79))
  - Network Delay Simulator
    - Add reproducible variable-rate simulation ([977949112](https://github.com/fdio/vpp/commit/977949112))
  - OSPF
    - Add OSPFv2 plugin ([797f1b923](https://github.com/fdio/vpp/commit/797f1b923))
  - QUIC protocol
    - Expose wire stream IDs to applications ([73fa91dd4](https://github.com/fdio/vpp/commit/73fa91dd4))
  - RDMA (ibverb) driver
    - Configurable rss hash fields ([d2518f42e](https://github.com/fdio/vpp/commit/d2518f42e))
  - SPDK NVMe/TCP Target
    - Add in-process NVMe/TCP target plugin ([03b2171cf](https://github.com/fdio/vpp/commit/03b2171cf))
    - Allow explicit nvme pci attach via vfio ([259cbd782](https://github.com/fdio/vpp/commit/259cbd782))
  - Soft RSS
    - Allow soft-rss on interfaces in YAML config ([4095b5b95](https://github.com/fdio/vpp/commit/4095b5b95))
  - VPP Perf
    - Add linux socket client and server ([7bbec3c69](https://github.com/fdio/vpp/commit/7bbec3c69))
  - VRRP
    - Allow vrrp key on interfaces in YAML config ([e3b525d90](https://github.com/fdio/vpp/commit/e3b525d90))
  - Wireguard
    - Allow wireguard interfaces in YAML config ([445a07e51](https://github.com/fdio/vpp/commit/445a07e51))
  - Geneve
    - Add YAML config ([782fc1a8a](https://github.com/fdio/vpp/commit/782fc1a8a))
  - Memif device driver
    - Allow memif interfaces in YAML config ([762d50f24](https://github.com/fdio/vpp/commit/762d50f24))
  - Performance counter
    - Add AMD Zen core events ([51017cdbc](https://github.com/fdio/vpp/commit/51017cdbc))
    - Allow perfmon section in YAML config ([092586dfd](https://github.com/fdio/vpp/commit/092586dfd))
    - Add intel cache-data bundle ([4bea7a9e2](https://github.com/fdio/vpp/commit/4bea7a9e2))
  - Pipe device
    - Allow pipe interfaces in YAML config ([9037d8221](https://github.com/fdio/vpp/commit/9037d8221))
  - Snort plugin
    - Allow snort instances and interfaces in YAML config ([c7b65219e](https://github.com/fdio/vpp/commit/c7b65219e))
  - Ssh plugin
    - Add ssh plugin ([19ee362ba](https://github.com/fdio/vpp/commit/19ee362ba))
    - Allow ssh-server section in YAML config ([d4dcbabe3](https://github.com/fdio/vpp/commit/d4dcbabe3))
- Realtek RTL8125/8126/8127 (rge) device driver
  - Add Realtek RTL8125/8126/8127 driver ([56b1d85ec](https://github.com/fdio/vpp/commit/56b1d85ec))
- VNET
  - - IP6 Neighbor Discovery
    - Add ND, RA, autoconfig and DAD to YAML config ([b4f5c3615](https://github.com/fdio/vpp/commit/b4f5c3615))
  - Crypto Infra
    - Add async engines with enqueue and dequeue nodes ([44f7b7682](https://github.com/fdio/vpp/commit/44f7b7682))
    - Allow crypto engines and handlers in YAML config ([2c98e6649](https://github.com/fdio/vpp/commit/2c98e6649))
    - Add AES-128-CMAC ([eab640c77](https://github.com/fdio/vpp/commit/eab640c77))
  - GRE
    - Allow gre interfaces in YAML config ([17b342ec9](https://github.com/fdio/vpp/commit/17b342ec9))
  - IPSec
    - Allow IPsec sections and interfaces in YAML config ([f920be13e](https://github.com/fdio/vpp/commit/f920be13e))
  - IPv4 LPM
    - Add router section to YAML config ([20c0f2d85](https://github.com/fdio/vpp/commit/20c0f2d85))
  - Interface Common
    - Add interfaces section to YAML config ([7bb16bda5](https://github.com/fdio/vpp/commit/7bb16bda5))
  - L2
    - Add bridges and xconnects to YAML config ([330673d01](https://github.com/fdio/vpp/commit/330673d01))
  - Link Bonding
    - Allow bond interfaces in YAML config ([61c4d8c05](https://github.com/fdio/vpp/commit/61c4d8c05))
  - New Device Drivers Infra
    - Allow drivers to specify DMA address space constraints ([0029d0d30](https://github.com/fdio/vpp/commit/0029d0d30))
    - Add generic SFP/QSFP module EEPROM read support ([ae2774f1a](https://github.com/fdio/vpp/commit/ae2774f1a))
    - Add plain\_text format argument ([339099531](https://github.com/fdio/vpp/commit/339099531))
    - Add DMA slab allocator ([5a49f0275](https://github.com/fdio/vpp/commit/5a49f0275))
    - Add crypto accelerator device support ([337624632](https://github.com/fdio/vpp/commit/337624632))
    - Add rss hash fields and function ([335c7d4fa](https://github.com/fdio/vpp/commit/335c7d4fa))
    - Allow dev interfaces in YAML config ([41f13fd38](https://github.com/fdio/vpp/commit/41f13fd38))
  - SPAN
    - Allow span key on interfaces in YAML config ([1e48f3455](https://github.com/fdio/vpp/commit/1e48f3455))
  - Session Layer
    - Make app event flush limit configurable ([7b21d4786](https://github.com/fdio/vpp/commit/7b21d4786))
    - Autotune rx fifo sizes ([88fb213d4](https://github.com/fdio/vpp/commit/88fb213d4))
    - Autotune tx fifo sizes ([2dafdd487](https://github.com/fdio/vpp/commit/2dafdd487))
  - StateFul Data Plane
    - Per-tenant pre-filter for new sessions ([87923a8d7](https://github.com/fdio/vpp/commit/87923a8d7))
  - TAP Drivers
    - Allow tap and tun interfaces in YAML config ([4391709a4](https://github.com/fdio/vpp/commit/4391709a4))
    - Add vhost-vdpa backend ([46bf7610b](https://github.com/fdio/vpp/commit/46bf7610b))
  - TCP
    - Add cubic hystart++ support RFC 9406 ([243b86ffb](https://github.com/fdio/vpp/commit/243b86ffb))
    - Report duplicate segments with dsack ([84e2d0ad6](https://github.com/fdio/vpp/commit/84e2d0ad6))
    - Add TCP-AO, TCP-MD5 and GTSM ([865f16555](https://github.com/fdio/vpp/commit/865f16555))
    - Set the DSCP of connections ([d92887cf5](https://github.com/fdio/vpp/commit/d92887cf5))
    - Support deferred rx buffers in fifo ll ([175f9b622](https://github.com/fdio/vpp/commit/175f9b622))
  - UDP
    - Add S-BFD port 7784 to the UDP port lists ([480ce8d2f](https://github.com/fdio/vpp/commit/480ce8d2f))
  - VXLAN
    - Add YAML config ([df01cbdf0](https://github.com/fdio/vpp/commit/df01cbdf0))
  - Vhost User Driver
    - Support the reply ack protocol feature ([75c8f7c52](https://github.com/fdio/vpp/commit/75c8f7c52))
    - Support more than 8 memory regions ([704ff279e](https://github.com/fdio/vpp/commit/704ff279e))
    - Add the in-order feature ([8c62994f4](https://github.com/fdio/vpp/commit/8c62994f4))
    - Allow vhost-user interfaces in YAML config ([bcca01cf9](https://github.com/fdio/vpp/commit/bcca01cf9))
- VPP Main App
  - Build binary-api from API descriptors ([2771eb9fa](https://github.com/fdio/vpp/commit/2771eb9fa))
- Vector Library
  - Add timestamps to log output ([75299e8a3](https://github.com/fdio/vpp/commit/75299e8a3))
  - Continue cli lines ending with a backslash ([f1e866c2a](https://github.com/fdio/vpp/commit/f1e866c2a))
  - Add YAML startup config ([93f6fc4ef](https://github.com/fdio/vpp/commit/93f6fc4ef))
  - Add a socket which shares the event log ([6ace631db](https://github.com/fdio/vpp/commit/6ace631db))
- Virtio PCI Ethernet device driver
  - Add native virtio PCI driver ([b9bc80ff6](https://github.com/fdio/vpp/commit/b9bc80ff6))
  - Configurable rss hash fields ([fa0198821](https://github.com/fdio/vpp/commit/fa0198821))

## Known issues

For the full list of issues please refer to fd.io [GitHub](https://github.com/fdio/vpp/issues).

## Fixed issues

For the full list of fixed issues please refer to:
- fd.io [GitHub](https://github.com/fdio/vpp/issues)
- git [commit log](https://git.fd.io/vpp/log/?h=master)


## API changes

Description of results:

* _Definition changed_: indicates that the API file was modified between releases.
* _Only in image_: indicates the API is new for this release.
* _Only in file_: indicates the API has been removed in this release.

Message Name                                                 | Result
-------------------------------------------------------------|------------------
ddos_filter_counters_clear                                   | only in image
ddos_filter_counters_clear_reply                             | only in image
ddos_filter_counters_get                                     | only in image
ddos_filter_counters_get_reply                               | only in image
ddos_filter_interface_enable_disable                         | only in image
ddos_filter_interface_enable_disable_reply                   | only in image
ddos_filter_psample_enable                                   | only in image
ddos_filter_psample_enable_reply                             | only in image
ddos_filter_rule_add                                         | only in image
ddos_filter_rule_add_batch                                   | only in image
ddos_filter_rule_add_batch_reply                             | only in image
ddos_filter_rule_add_reply                                   | only in image
ddos_filter_rule_del_all                                     | only in image
ddos_filter_rule_del_all_reply                               | only in image
ddos_filter_rule_del                                         | only in image
ddos_filter_rule_del_reply                                   | only in image
ddos_filter_rule_details                                     | only in image
ddos_filter_rule_dump                                        | only in image
ddos_filter_rule_stats_set                                   | only in image
ddos_filter_rule_stats_set_reply                             | only in image
get_api_msg_json                                             | only in image
get_api_msg_json_reply                                       | only in image
get_api_msg_list                                             | only in image
get_api_msg_list_reply                                       | only in image
ikev2_initiate_rekey_ike_sa                                  | only in image
ikev2_initiate_rekey_ike_sa_reply                            | only in image
ikev2_profile_set_auth_ca                                    | only in image
ikev2_profile_set_auth_ca_reply                              | only in image
ikev2_set_ike_sa_lifetime                                    | only in image
ikev2_set_ike_sa_lifetime_reply                              | only in image
ikev2_set_local_cert                                         | only in image
ikev2_set_local_cert_reply                                   | only in image
lb_add_del_vip_v3                                            | only in image
lb_add_del_vip_v3_reply                                      | only in image
selog_event_type_details                                     | only in file
selog_event_type_dump                                        | only in file
selog_event_type_string_details                              | only in file
selog_event_type_string_dump                                 | only in file
selog_get_shm                                                | only in file
selog_get_shm_reply                                          | only in file
selog_get_string_table                                       | only in file
selog_get_string_table_reply                                 | only in file
selog_track_details                                          | only in file
selog_track_dump                                             | only in file
sfdp_get_pre_filter                                          | only in image
sfdp_get_pre_filter_reply                                    | only in image
sfdp_kill_session_batch                                      | only in image
sfdp_kill_session_batch_reply                                | only in image
sfdp_pre_filter_details                                      | only in image
sfdp_pre_filter_dump                                         | only in image
sfdp_set_pre_filter                                          | only in image
sfdp_set_pre_filter_reply                                    | only in image
sfdp_set_sp_node_v2                                          | only in image
sfdp_set_sp_node_v2_reply                                    | only in image
sfdp_status                                                  | only in image
sfdp_status_reply                                            | only in image

Found 56 api message signature differences


### Newly deprecated API messages

These messages are still there in the API, but can and probably
will disappear in the next release.

- create_vhost_user_if
- create_vhost_user_if_reply
- memclnt_create
- memclnt_create_reply
- modify_vhost_user_if
- modify_vhost_user_if_reply
- sfdp_set_sp_node
- sfdp_set_sp_node_reply

### In-progress API messages

These messages are provided for testing and experimentation only.
They are *not* subject to any compatibility process,
and therefore can arbitrarily change or disappear at *any* moment.
Also they may have less than satisfactory testing, making
them unsuitable for other use than the technology preview.
If you are intending to use these messages in production projects,
please collaborate with the feature maintainer on their productization.

- abf_itf_attach_add_del
- abf_itf_attach_add_del_reply
- abf_itf_attach_details
- abf_itf_attach_dump
- abf_plugin_get_version
- abf_plugin_get_version_reply
- abf_policy_add_del
- abf_policy_add_del_reply
- abf_policy_details
- abf_policy_dump
- acl_plugin_use_hash_lookup_get
- acl_plugin_use_hash_lookup_get_reply
- acl_plugin_use_hash_lookup_set
- acl_plugin_use_hash_lookup_set_reply
- bpf_trace_filter_set
- bpf_trace_filter_set_reply
- bpf_trace_filter_set_v2
- bpf_trace_filter_set_v2_reply
- det44_get_timeouts_reply
- det44_set_timeouts
- det44_set_timeouts_reply
- dev_attach
- dev_attach_reply
- dev_create_port_if
- dev_create_port_if_reply
- dev_detach
- dev_detach_reply
- dev_remove_port_if
- dev_remove_port_if_reply
- flowprobe_get_params
- flowprobe_get_params_reply
- flowprobe_interface_add_del
- flowprobe_interface_add_del_reply
- flowprobe_interface_details
- flowprobe_interface_dump
- flowprobe_set_params
- flowprobe_set_params_reply
- gbp_bridge_domain_add
- gbp_bridge_domain_add_reply
- gbp_bridge_domain_del
- gbp_bridge_domain_del_reply
- gbp_bridge_domain_details
- gbp_bridge_domain_dump
- gbp_bridge_domain_dump_reply
- gbp_contract_add_del
- gbp_contract_add_del_reply
- gbp_contract_details
- gbp_contract_dump
- gbp_endpoint_add
- gbp_endpoint_add_reply
- gbp_endpoint_del
- gbp_endpoint_del_reply
- gbp_endpoint_details
- gbp_endpoint_dump
- gbp_endpoint_group_add
- gbp_endpoint_group_add_reply
- gbp_endpoint_group_del
- gbp_endpoint_group_del_reply
- gbp_endpoint_group_details
- gbp_endpoint_group_dump
- gbp_ext_itf_add_del
- gbp_ext_itf_add_del_reply
- gbp_ext_itf_details
- gbp_ext_itf_dump
- gbp_recirc_add_del
- gbp_recirc_add_del_reply
- gbp_recirc_details
- gbp_recirc_dump
- gbp_route_domain_add
- gbp_route_domain_add_reply
- gbp_route_domain_del
- gbp_route_domain_del_reply
- gbp_route_domain_details
- gbp_route_domain_dump
- gbp_route_domain_dump_reply
- gbp_subnet_add_del
- gbp_subnet_add_del_reply
- gbp_subnet_details
- gbp_subnet_dump
- gbp_vxlan_tunnel_add
- gbp_vxlan_tunnel_add_reply
- gbp_vxlan_tunnel_del
- gbp_vxlan_tunnel_del_reply
- gbp_vxlan_tunnel_details
- gbp_vxlan_tunnel_dump
- gtpu_add_del_forward
- gtpu_add_del_forward_reply
- gtpu_add_del_tunnel_v2
- gtpu_add_del_tunnel_v2_reply
- gtpu_get_transfer_counts
- gtpu_get_transfer_counts_reply
- gtpu_tunnel_v2_details
- gtpu_tunnel_v2_dump
- ikev2_child_sa_v2_details
- ikev2_child_sa_v2_dump
- ikev2_initiate_del_child_sa
- ikev2_initiate_del_child_sa_reply
- ikev2_initiate_del_ike_sa
- ikev2_initiate_del_ike_sa_reply
- ikev2_initiate_rekey_child_sa
- ikev2_initiate_rekey_child_sa_reply
- ikev2_initiate_rekey_ike_sa
- ikev2_initiate_rekey_ike_sa_reply
- ikev2_initiate_sa_init
- ikev2_initiate_sa_init_reply
- ikev2_nonce_get
- ikev2_nonce_get_reply
- ikev2_profile_add_del
- ikev2_profile_add_del_reply
- ikev2_profile_details
- ikev2_profile_disable_natt
- ikev2_profile_disable_natt_reply
- ikev2_profile_dump
- ikev2_profile_set_auth
- ikev2_profile_set_auth_ca
- ikev2_profile_set_auth_ca_reply
- ikev2_profile_set_auth_reply
- ikev2_profile_set_id
- ikev2_profile_set_id_reply
- ikev2_profile_set_ipsec_udp_port
- ikev2_profile_set_ipsec_udp_port_reply
- ikev2_profile_set_liveness
- ikev2_profile_set_liveness_reply
- ikev2_profile_set_ts
- ikev2_profile_set_ts_reply
- ikev2_profile_set_udp_encap
- ikev2_profile_set_udp_encap_reply
- ikev2_sa_v3_details
- ikev2_sa_v3_dump
- ikev2_set_esp_transforms
- ikev2_set_esp_transforms_reply
- ikev2_set_ike_sa_lifetime
- ikev2_set_ike_sa_lifetime_reply
- ikev2_set_ike_transforms
- ikev2_set_ike_transforms_reply
- ikev2_set_local_cert
- ikev2_set_local_cert_reply
- ikev2_set_local_key
- ikev2_set_local_key_reply
- ikev2_set_responder
- ikev2_set_responder_hostname
- ikev2_set_responder_hostname_reply
- ikev2_set_responder_reply
- ikev2_set_sa_lifetime
- ikev2_set_sa_lifetime_reply
- ikev2_set_tunnel_interface
- ikev2_set_tunnel_interface_reply
- ikev2_traffic_selector_details
- ikev2_traffic_selector_dump
- ip_neighbor_config_get
- ip_neighbor_config_get_reply
- ip_route_add_del_v2
- ip_route_add_del_v2_reply
- ip_route_lookup_v2
- ip_route_lookup_v2_reply
- ip_route_v2_details
- ip_route_v2_dump
- ip_session_redirect_add
- ip_session_redirect_add_reply
- ip_session_redirect_add_v2
- ip_session_redirect_add_v2_reply
- ip_session_redirect_del
- ip_session_redirect_del_reply
- ip_session_redirect_details
- ip_session_redirect_dump
- l2_emulation
- l2_emulation_reply
- lcp_default_ns_get_reply
- lcp_default_ns_set
- lcp_default_ns_set_reply
- lcp_itf_pair_add_del_v2
- lcp_itf_pair_add_del_v2_reply
- lcp_itf_pair_add_del_v3
- lcp_itf_pair_add_del_v3_reply
- lcp_itf_pair_details
- lldp_details
- mdata_enable_disable
- mdata_enable_disable_reply
- nat44_ed_vrf_tables_v2_details
- nat44_ed_vrf_tables_v2_dump
- nat44_ei_add_del_address_range
- nat44_ei_add_del_address_range_reply
- nat44_ei_add_del_static_mapping
- nat44_ei_add_del_static_mapping_reply
- nat44_ei_address_details
- nat44_ei_address_dump
- nat44_ei_del_session
- nat44_ei_del_session_reply
- nat44_ei_del_user
- nat44_ei_del_user_reply
- nat44_ei_forwarding_enable_disable
- nat44_ei_forwarding_enable_disable_reply
- nat44_ei_ha_flush
- nat44_ei_ha_flush_reply
- nat44_ei_ha_resync
- nat44_ei_ha_resync_completed_event
- nat44_ei_ha_resync_reply
- nat44_ei_ha_set_failover
- nat44_ei_ha_set_failover_reply
- nat44_ei_ha_set_listener
- nat44_ei_ha_set_listener_reply
- nat44_ei_interface_add_del_feature
- nat44_ei_interface_add_del_feature_reply
- nat44_ei_interface_details
- nat44_ei_interface_dump
- nat44_ei_ipfix_enable_disable
- nat44_ei_ipfix_enable_disable_reply
- nat44_ei_plugin_enable_disable
- nat44_ei_plugin_enable_disable_reply
- nat44_ei_set_addr_and_port_alloc_alg
- nat44_ei_set_addr_and_port_alloc_alg_reply
- nat44_ei_set_fq_options
- nat44_ei_set_fq_options_reply
- nat44_ei_set_mss_clamping
- nat44_ei_set_mss_clamping_reply
- nat44_ei_set_timeouts
- nat44_ei_set_timeouts_reply
- nat44_ei_set_workers
- nat44_ei_set_workers_reply
- nat44_ei_show_fq_options
- nat44_ei_show_fq_options_reply
- nat44_ei_show_running_config
- nat44_ei_show_running_config_reply
- nat44_ei_static_mapping_details
- nat44_ei_static_mapping_dump
- nat44_ei_user_details
- nat44_ei_user_dump
- nat44_ei_user_session_details
- nat44_ei_user_session_dump
- nat44_ei_user_session_v2_details
- nat44_ei_user_session_v2_dump
- nat44_ei_worker_details
- nat44_ei_worker_dump
- nat64_plugin_enable_disable
- nat64_plugin_enable_disable_reply
- npol_configure_policies
- npol_configure_policies_reply
- npol_get_version
- npol_get_version_reply
- npol_ipset_add_del_members
- npol_ipset_add_del_members_reply
- npol_ipset_create
- npol_ipset_create_reply
- npol_ipset_delete
- npol_ipset_delete_reply
- npol_policy_create
- npol_policy_create_reply
- npol_policy_delete
- npol_policy_delete_reply
- npol_policy_update
- npol_policy_update_reply
- npol_rule_create
- npol_rule_create_reply
- npol_rule_delete
- npol_rule_delete_reply
- npol_rule_update
- npol_rule_update_reply
- npt66_binding_add_del
- npt66_binding_add_del_reply
- oddbuf_enable_disable
- oddbuf_enable_disable_reply
- pg_interface_enable_disable_coalesce
- pg_interface_enable_disable_coalesce_reply
- ping_finished_event
- pnat_binding_add
- pnat_binding_add_reply
- pnat_binding_add_v2
- pnat_binding_add_v2_reply
- pnat_binding_attach
- pnat_binding_attach_reply
- pnat_binding_del
- pnat_binding_del_reply
- pnat_binding_detach
- pnat_binding_detach_reply
- pnat_bindings_details
- pnat_bindings_get
- pnat_bindings_get_reply
- pnat_flow_lookup
- pnat_flow_lookup_reply
- pnat_interfaces_details
- pnat_interfaces_get
- pnat_interfaces_get_reply
- pvti_interface_create
- pvti_interface_create_reply
- pvti_interface_delete
- pvti_interface_delete_reply
- pvti_interface_details
- pvti_interface_dump
- sample_macswap_enable_disable
- sample_macswap_enable_disable_reply
- set_ip_flow_hash_v3
- set_ip_flow_hash_v3_reply
- sfdp_gateway_geneve_input_enable_disable
- sfdp_gateway_geneve_input_enable_disable_reply
- sfdp_gateway_set_geneve_output
- sfdp_gateway_set_geneve_output_reply
- sfdp_interface_input_set
- sfdp_interface_input_set_reply
- sfdp_nat_alloc_pool_add_del
- sfdp_nat_alloc_pool_add_del_reply
- sfdp_nat_set_external_interface
- sfdp_nat_set_external_interface_reply
- sfdp_nat_snat_set_unset
- sfdp_nat_snat_set_unset_reply
- sfdp_tcp_session_details
- sfdp_tcp_session_dump
- sflow_direction_get
- sflow_direction_get_reply
- sflow_direction_set
- sflow_direction_set_reply
- sflow_drop_monitoring_get
- sflow_drop_monitoring_get_reply
- sflow_drop_monitoring_set
- sflow_drop_monitoring_set_reply
- sflow_enable_disable
- sflow_enable_disable_reply
- sflow_header_bytes_get
- sflow_header_bytes_get_reply
- sflow_header_bytes_set
- sflow_header_bytes_set_reply
- sflow_interface_details
- sflow_interface_dump
- sflow_polling_interval_get
- sflow_polling_interval_get_reply
- sflow_polling_interval_set
- sflow_polling_interval_set_reply
- sflow_sampling_rate_get
- sflow_sampling_rate_get_reply
- sflow_sampling_rate_set
- sflow_sampling_rate_set_reply
- sr_localsid_add_del_v2
- sr_localsid_add_del_v2_reply
- sr_localsids_with_packet_stats_details
- sr_localsids_with_packet_stats_dump
- sr_mobile_localsid_add_del
- sr_mobile_localsid_add_del_reply
- sr_mobile_policy_add
- sr_mobile_policy_add_reply
- sr_policies_with_sl_index_details
- sr_policies_with_sl_index_dump
- sr_policy_add_v2
- sr_policy_add_v2_reply
- sr_policy_mod_v2
- sr_policy_mod_v2_reply
- sw_interface_ip6nd_ra_details
- sw_interface_ip6nd_ra_dump
- sw_interface_set_vxlan_gbp_bypass
- sw_interface_set_vxlan_gbp_bypass_reply
- test_addresses
- test_addresses2
- test_addresses2_reply
- test_addresses3
- test_addresses3_reply
- test_addresses_reply
- test_empty
- test_empty_reply
- test_enum
- test_enum_reply
- test_interface
- test_interface_reply
- test_prefix
- test_prefix_reply
- test_string
- test_string2
- test_string2_reply
- test_string_reply
- test_vla
- test_vla2
- test_vla2_reply
- test_vla3
- test_vla3_reply
- test_vla4
- test_vla4_reply
- test_vla5
- test_vla5_reply
- test_vla_reply
- test_week
- test_week_reply
- tm_sys_get_capabilities
- tm_sys_get_capabilities_reply
- tm_sys_level_get_capabilities
- tm_sys_level_get_capabilities_reply
- tm_sys_node_add
- tm_sys_node_add_reply
- tm_sys_node_delete
- tm_sys_node_delete_reply
- tm_sys_node_read_stats
- tm_sys_node_read_stats_reply
- tm_sys_node_resume
- tm_sys_node_resume_reply
- tm_sys_node_sched_weight_update
- tm_sys_node_sched_weight_update_reply
- tm_sys_node_shaper_update
- tm_sys_node_shaper_update_reply
- tm_sys_node_suspend
- tm_sys_node_suspend_reply
- tm_sys_shaper_profile_create
- tm_sys_shaper_profile_create_reply
- tm_sys_shaper_profile_delete
- tm_sys_shaper_profile_delete_reply
- tm_sys_start_tm
- tm_sys_start_tm_reply
- tm_sys_stop_tm
- tm_sys_stop_tm_reply
- trace_capture_packets
- trace_capture_packets_reply
- trace_clear_cache
- trace_clear_cache_reply
- trace_clear_capture
- trace_clear_capture_reply
- trace_details
- trace_dump
- trace_dump_reply
- trace_filter_function_details
- trace_filter_function_dump
- trace_set_filter_function
- trace_set_filter_function_reply
- trace_set_filters
- trace_set_filters_reply
- trace_v2_details
- trace_v2_dump
- tracenode_enable_disable
- tracenode_enable_disable_reply
- tracepath_details
- tracepath_dump
- vxlan_gbp_tunnel_add_del
- vxlan_gbp_tunnel_add_del_reply
- vxlan_gbp_tunnel_details
- vxlan_gbp_tunnel_dump
- want_ping_finished_events
- want_ping_finished_events_reply
- wireguard_peer_add_v2
- wireguard_peer_add_v2_reply
- wireguard_peers_v2_details
- wireguard_peers_v2_dump

### Patches that changed API definitions

| @c src/vlibapi/memclnt.api ||
| ------- | ------- |
| [7df32af6a](https://github.com/fdio/vpp/commit/7df32af6a) | api: get the API of one request message |
| [32877c914](https://github.com/fdio/vpp/commit/32877c914) | vlib: split vlibmemory between vlib and vlibapi |

| @c src/plugins/mactime/mactime.api ||
| ------- | ------- |
| [2771eb9fa](https://github.com/fdio/vpp/commit/2771eb9fa) | vpp: build binary-api from API descriptors |
| [9310c88eb](https://github.com/fdio/vpp/commit/9310c88eb) | mactime: write the time ranges as strings |
| [46bd64c96](https://github.com/fdio/vpp/commit/46bd64c96) | mactime: upstream bugfixes |

| @c src/plugins/gtpu/gtpu.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/p2p-eth/p2p_ethernet.api ||
| ------- | ------- |
| [01fb5539f](https://github.com/fdio/vpp/commit/01fb5539f) | p2p-eth: move p2p ethernet to a plugin |

| @c src/plugins/bfd/bfd.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |
| [258bd72bc](https://github.com/fdio/vpp/commit/258bd72bc) | bfd: move to a plugin |

| @c src/plugins/dns/dns.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/nat/pnat/pnat.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |
| [fbcea673e](https://github.com/fdio/vpp/commit/fbcea673e) | nat: declare the PNAT mask as an enum of flags |
| [20e713d01](https://github.com/fdio/vpp/commit/20e713d01) | api: format, size and byte order of messages using the descriptors |

| @c src/plugins/nat/nat44-ei/nat44_ei.api ||
| ------- | ------- |
| [20e713d01](https://github.com/fdio/vpp/commit/20e713d01) | api: format, size and byte order of messages using the descriptors |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/nat/nat44-ed/nat44_ed.api ||
| ------- | ------- |
| [20e713d01](https://github.com/fdio/vpp/commit/20e713d01) | api: format, size and byte order of messages using the descriptors |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/nat/nat64/nat64.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/stn/stn.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/npol/npol.api ||
| ------- | ------- |
| [20e713d01](https://github.com/fdio/vpp/commit/20e713d01) | api: format, size and byte order of messages using the descriptors |

| @c src/plugins/dhcp/dhcp.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/dhcp/dhcp6_pd_client_cp.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/vmxnet3/vmxnet3.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/srv6-mobile/sr_mobile.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/map/map.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/srmpls/sr_mpls.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/ioam/udp-ping/udp_ping.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/ioam/lib-pot/pot.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/nsh/nsh.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/ddos_filter/ddos_filter.api ||
| ------- | ------- |
| [7a341bcd1](https://github.com/fdio/vpp/commit/7a341bcd1) | ddos_filter: RFC 8955 FlowSpec filter for volumetric DDoS mitigation |

| @c src/plugins/linux-cp/lcp.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/pipe/pipe.api ||
| ------- | ------- |
| [54af11ea6](https://github.com/fdio/vpp/commit/54af11ea6) | pipe: move the pipe device to a plugin |

| @c src/plugins/wireguard/wireguard.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/abf/abf.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/igmp/igmp.api ||
| ------- | ------- |
| [d232d49b1](https://github.com/fdio/vpp/commit/d232d49b1) | igmp: default igmp_dump to all interfaces |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/lb/lb_types.api ||
| ------- | ------- |
| [dd528ee79](https://github.com/fdio/vpp/commit/dd528ee79) | lb: add NAT6_NOPORT encap type |

| @c src/plugins/lb/lb.api ||
| ------- | ------- |
| [dd528ee79](https://github.com/fdio/vpp/commit/dd528ee79) | lb: add NAT6_NOPORT encap type |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/mss_clamp/mss_clamp.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |

| @c src/plugins/policer/policer.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/urpf/urpf.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/l2tp/l2tp.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/vrrp/vrrp.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/l3xc/l3xc.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/lisp/lisp-cp/one.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/lisp/lisp-cp/lisp.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/lisp/lisp-gpe/lisp_gpe.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/npt66/npt66.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |

| @c src/plugins/snort/snort.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/vhost-user/vhost_user.api ||
| ------- | ------- |
| [2f7a00fdb](https://github.com/fdio/vpp/commit/2f7a00fdb) | vhost-user: move the plugin to plugins/vhost-user |

| @c src/plugins/ikev2/ikev2.api ||
| ------- | ------- |
| [5e3699497](https://github.com/fdio/vpp/commit/5e3699497) | ikev2: verify the peer certificate with a CA |
| [ef8b39ce5](https://github.com/fdio/vpp/commit/ef8b39ce5) | ikev2: send the local certificate with signatures |
| [6e978b3de](https://github.com/fdio/vpp/commit/6e978b3de) | ikev2: rekey the IKE SA from this side |
| [f447270ea](https://github.com/fdio/vpp/commit/f447270ea) | ikev2: define the node counters in C |
| [e1778459d](https://github.com/fdio/vpp/commit/e1778459d) | ikev2: retransmit requests and send one at a time |
| [9ee8e35f9](https://github.com/fdio/vpp/commit/9ee8e35f9) | ikev2: add RFC 7427 digital signature authentication |
| [20e713d01](https://github.com/fdio/vpp/commit/20e713d01) | api: format, size and byte order of messages using the descriptors |

| @c src/plugins/pvti/pvti.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/nsim/nsim.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/lldp/lldp.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/plugins/tracedump/graph.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vlib/api/vlib.api ||
| ------- | ------- |
| [32877c914](https://github.com/fdio/vpp/commit/32877c914) | vlib: split vlibmemory between vlib and vlibapi |

| @c src/vat2/test/vat2_test.api ||
| ------- | ------- |
| [cf66f49c2](https://github.com/fdio/vpp/commit/cf66f49c2) | api: write times of a week as strings |

| @c src/vnet/ethernet/ethernet_types.api ||
| ------- | ------- |
| [80b640f40](https://github.com/fdio/vpp/commit/80b640f40) | api: declare how types are written as strings |

| @c src/vnet/srv6/sr.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/mpls/mpls.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/bier/bier.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/arp/arp.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |

| @c src/vnet/ip-neighbor/ip_neighbor.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/interface.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/bonding/bond.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/sfdp/sfdp_types.api ||
| ------- | ------- |
| [87923a8d7](https://github.com/fdio/vpp/commit/87923a8d7) | sfdp: per-tenant pre-filter for new sessions |

| @c src/vnet/sfdp/sfdp.api ||
| ------- | ------- |
| [87923a8d7](https://github.com/fdio/vpp/commit/87923a8d7) | sfdp: per-tenant pre-filter for new sessions |
| [7ca90c0c7](https://github.com/fdio/vpp/commit/7ca90c0c7) | sfdp: add sfdp status API |
| [07f9966f0](https://github.com/fdio/vpp/commit/07f9966f0) | sfdp: add api sfdp_kill_session_batch |

| @c src/vnet/ipfix-export/ipfix_export.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/ip/punt.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/ip/ip_types.api ||
| ------- | ------- |
| [80b640f40](https://github.com/fdio/vpp/commit/80b640f40) | api: declare how types are written as strings |

| @c src/vnet/ip/ip.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |
| [9b852008f](https://github.com/fdio/vpp/commit/9b852008f) | ip6-nd: do not learn our own addresses |

| @c src/vnet/classify/classify.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/tcp/tcp.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/qos/qos.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/pg/pg.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/ipsec/ipsec.api ||
| ------- | ------- |
| [533399953](https://github.com/fdio/vpp/commit/533399953) | vppapigen: move the node counters from .api files to C |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |
| [00ecab4b1](https://github.com/fdio/vpp/commit/00ecab4b1) | crypto: make the async path dropless |

| @c src/vnet/session/session.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |

| @c src/vnet/l2/l2.api ||
| ------- | ------- |
| [b93011f64](https://github.com/fdio/vpp/commit/b93011f64) | api: fix the descriptions of the fields in the comments |


