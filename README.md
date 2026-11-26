[![news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/tresiass96/news-image-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/tresiass96/news-image-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125)

# The World in One Page — 25 November 2026

An entry for the [make.fun news-image-20261125 bounty](https://make.fun/bounty/news-image-20261125): sum up 25 November's world news in one image.

`entry.png` is a 1024×1024 newspaper front page with 21 stories: three heroes across regions (the Houthi claim of a strike on Saudi Arabia's Ras Tanura refinery; the UK energy price cap rising 26% to £2,166; and the Bogor illegal gold-mine flood — 9 dead, 17 still trapped, the 25 November toll), six mid-band stories (including Trump's proposed tariffs on 14 partners, the Cairo fuel-tanker fire that killed 31, the Kospi's 6.2% plunge, the leaked Rosstat death toll of 490,334 Russian soldiers, Ramaphosa's Phala Phala court win, and Israel killing Hamas security chief Abu al-Ouf), eight briefs (including the Sudan drone strike that killed 19, the Mississippi plane crash, Bangladesh's 36% garment-pay rise, Shenzhou-24 carrying the first Pakistani into orbit, US growth revised to 4.3%, the postponed Macy's 100th parade, the record 2,100 migrants landing on El Hierro in a day, and Russia's record $606bn military budget) and four micro items (including the Cartagena hostages freed and Venezuela's $237.5bn debt reveal), plus a CLAIMED vs CONFIRMED box that separates unverified claims (the refinery strike, IRGC mine claims in Hormuz) from confirmed facts.

v2 swaps four items (two briefs, two micro) after v1 scored 0.9665 provisional (10-2-0): the El Hierro migrant record and Russia's military budget replace a minor diplomatic expulsion and a regulator lawsuit; the Cartagena rescue and Venezuela's debt reveal replace a 24 Nov sports record and a business deal. The three heroes are unchanged.

v3 swaps one micro item: the Gaza storm threatening 1.76m people in tents replaces the 23 Nov Andy Taylor obituary — the last item on the page not genuinely from 25 November. All five verified reserve stories from research are now on the page.

The page uses the readable 21-story frame that scored best in the sister news-image-20261126 bounty (0.9657 provisional): stories are swapped, never added — a denser 36-story version of that page scored worse (0.9121), so breadth here comes from fresher, stronger stories in the same slots, not from crowding the page. No story map or timeline strip: the masthead date is unmissable and the page is already full at 1024×1024.

Every casualty and market figure was verified against at least two sources (Reuters, AP, BBC Russian, Xinhua, Mediazona, Ofgem, BEA, CMSA, UKMTO, U.S. Coast Guard); closing market numbers are used, not intraday extremes. The date — Wednesday 25 November 2026 — is in the masthead, and each story is dated so the reader can see what is genuinely from 25 November. The Bogor toll uses the 25 November figures (9 dead, 17 trapped, per AP) — not the higher 26 November updates — and the Rosstat story is dated "first reported 23 Nov" so no older event is presented as 25 November news.

`main.ts` (Node, stdlib only) validates the PNG chunk by chunk (CRC-32 walk, IHDR 1024×1024, ends at IEND) and copies the exact bytes to `/output/entry.png`, so repeated runs are byte-identical.

## License

MIT — see [LICENSE](LICENSE).
