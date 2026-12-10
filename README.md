[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (----------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026)
[comment]: <> (            Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (----------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the)
[comment]: <> (GNU Affero General Public License as published)
[comment]: <> (by the Free Software Foundation, either version)
[comment]: <> (3 of the License.)

[comment]: <> (This program is distributed in the hope that it)
[comment]: <> (will be useful, but WITHOUT ANY WARRANTY;)
[comment]: <> (without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.)
[comment]: <> (See the GNU Affero General Public License)
[comment]: <> (for more details.)

[comment]: <> (You should have received a copy of the)
[comment]: <> (GNU Affero General Public License)
[comment]: <> (with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)

# Ethereum Virtual Machine File System (`evmfs`) Internet Engineering Task Force (IETF) Request for Comment (RFC)

<br/>
<div
   align="center">
  <img
     src="https://raw.githubusercontent.com/themartiancompany/evmfs-data/2fb357f70c07ab25ef5c74b6558d23e63f8a26e2/evmfs.png"
     width="500"
     align="center"
  />
</div>
<br/>
<br/>

This repository contains the Request For Comment (RFC) document which is to be sent to Internet Engineering Task Force
([IETF](
   https://www.ietf.org))
in order for the
[EVMFS](
  https://github.com/themartiancompany/evmfs)
to be considered in Internet standard.

EVMFS authors must say they are very skeptical having the IETF considering the protocol
an Internet Standard will be any useful for the protocol to successfully enter everybody's
Internet experience and we doubt the request will even be processed.
We think so for the following reasons:

- As far as we got, the IETF is mainly an US American-led organization.
  Since the authors are European and the request is not backed from an
  US-blessed UK university, so there are chances the working groups will
  be hostile to it a priori.

- As far as we got, during the past decades, US government controlled
  organizations have had the obligation to weaken internet protocols
  standards (apparently the *Dual_EC_DRBG* standard had weak defaults and
  the NSA knew but didn't admit until Snowden revealed).
  We do expect the NSA won't like the EVMFS and it will be hostile towards
  it, even though really the
  [EVMFS already even had in PQC encryption algorithms implemented as a default](
    https://github.com/themartiancompany/evm-gnupg)
  before the recent 2026 weakening of P-256.

- As a protocol, the EVMFS allows to build very large and scalable decentralized
  applications controlled by nobody which put at serious risk the profitability
  of many businesses currently dominated by American IT companies.
  Using the EVMFS in practice fundamentally changes how online hosting works
  because it makes so there's no difference between a blockchain network full node
  and an internet website host.
  Largely utilized, the EVMFS protocol disrupts current internet website hosting
  markets dynamics because it makes such activity permissionless and profitable
  by anybody on the Internet.

- The IETF working group for the OpenPGP standard has rejected the PQC algorithms
  draft presented by GNU Privacy Guard developers, so we had to add support for
  both standard drafts and that's a sign things are not going well.

- At a point in time, IETF standardization of the Jabber
  ([XMPP](
     https://xmpp.org)
  protocol brought that American corporations had it available to virtually
  almost every internet in the world (WhatsApp/Facebook, GTalk/Hangouts)
  but many protocol foundamentals such as
  - Jingle video conference,
  - server-side message archiving for seamless multi-device messaging
    (first XEP-0136 then XEP-303),
  - forward secrecy encryption for both MUCs (multi-user chats) and one-to-one
    chats (XEP-0384)
  have never been all present in any available implementation and when present,
  they have only been available for users of the specific social platform.
  Only recently, after years of efforts by the Jitsi developers is now available
  any free software implementation supporting all of those basic features
  simultaneously and still video-conferencing it's only available for
  users of that specific application.

- No IETF RFC have been sent in regard to Natural Language Processing (NLP)
  chat bots so maybe this whole idea of engineers internationally cooperating
  to make a better internet it's, like the mentality of EVMFS authors, a thing
  of the past.

- I'll make the RFC to explicitly state the
  [blockchain networks' undeletability property](
    https://github.com/themartiancompany/evmfs-docs/tree/master/Undeletability.md)
  a requirement for a blockchain network software to be said compliant with the EVMFS
  protocol.
  The reason is the EVMFS protocol grants *data undeletability* same as encryption
  protocol grants *data secrecy*.

  The EVMFS protocol is the protocol of the *undeletable web*,

- EVMFS authors is one person working for many, he wants an American corporation
  comparable wealth and influence all concentrated in his person because he thinks
  it's doable and this character's trait makes him hard to interact with except
  than in technical documents.

- As an internet protocol the EVMFS superseedes to
  [HTTP](
    https://en.wikipedia.org/wiki/HTTP)
  and
  [HTTPS](
    https://en.wikipedia.org/wiki/HTTPS)
  protocols, so many people who like those will naturally be hostile towards it
  as it makes their work less prominent.

### RFC draft

Search engines inform EVMFS authors we need to write like an XML
and format it using an IETF tool similar as when writing and compiling
a LaTex document. We didn't expect any different honestly.

I don't know if this is the place for a comprehensive list of
the software it had to be written for the EVMFS to work both as
computer program and a browser application.
Eventually I have to write looking at the dependency
graph, in particular for the Javascript version.

### Authors note

The development of the Ethereum Virtual Machine File System started
after the authors lost their financial independence and it has been
entirely sponsored by the authors' family.

We think it's quite ridiculous our family had to support us
writing a something it usually comes from billion dollars
worth corporations. At the same time since no big corporation
backs it we doubt the IETF will even consider this RFC.

Our main statement in this regard it is the intrinsic length of the
development process to properly profit from the protocol without
breaking our neutrality makes us just wanna stop interacting with
everybody, including family, go to a desert and never meet anybody
in person ever again because it's just what it happens when
you are not financially independent and you get help from
relatives while doing stuff it's done by people
in the 6-10 digits salaries or bonuses order of magnitude.
When it's not your family it may be even worse I know, but
at this point either we do get money in the 8-12 digits and become
like omnipresent in your digital life or we'll just trade
money and then use it to ruin everybody's life because it's
what one does when society doesn't work and it doesn't give
you what you want immediately despite you've proven to deserve it.

The above may sound like funny but it isn't.
I mean if you're reading this you're like part of the IETF
so you are more familiar with people writing internet
protocols than me. Are others in similar conditions as
EVMFS authors?
If yes, please, let us know.

### See also

- [Ethereum Virtual Machine File System Ethereum Imprevement Proposal (EIP) draft](
    https://github.com/themartiancompany/eips/tree/evmfs/EIPS/eip-5555.md).

## License

The Ethereum Virtual File System Internet Engineering Task Force (IETF) Request
For Comment (RFC) repository is released under the terms of the
GNU Affero General Public License Version 3 until the IETF will tell us
we need to release it under a different one in order for the RFC to be published
by them maybe.
